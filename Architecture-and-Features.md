# Architecture and Features

Decisiones de ingeniería detrás de `Orbit-IaC`, diseño de red/seguridad y plan de escalado por etapas.

---

## 1. Arquitectura Sin ALB ni EKS en v1 (Costo-Eficiencia + WebRTC)

**Objetivo:** Operar producción completa (SPA, API, WebSockets y SFU WebRTC) por ~\$18–\$25 USD/mes sin romper el tráfico UDP.

**Decisiones de diseño y trade-offs:**
- **Por qué no usar AWS ALB:** ALB opera en Capa 7 (HTTP/HTTPS) y no soporta tráfico UDP bidireccional requerido por Mediasoup (`UDP 10000-10100`). Combinar ALB + NLB sumaría ~\$20–\$45/mes.
- **Por qué no usar AWS EKS:** El plano de control cuesta ~\$73/mes antes de añadir nodos. Un host EC2 `t3.small` con Docker Compose en `network_mode: "host"` evita NAT de puente Docker y expone los puertos UDP directamente con una **Elastic IP** fija para `MEDIASOUP_ANNOUNCED_IP`.
- **Por qué Default VPC:** Evita ~\$32/mes por NAT Gateway manteniendo aislamiento mediante Security Groups estrictos e **IMDSv2 obligatorio** (`http_tokens = "required"`).

---

## 2. Hosting SPA Seguro (S3 Privado + CloudFront + OAC)

**Objetivo:** Servir `Orbit-Frontend` sobre HTTPS global con deep-linking de Angular y sin exponer el bucket S3 al público.

- **Origin Access Control (OAC):** El bucket `orbit-frontend-static-*` bloquea todo acceso público (`4/4` flags en `true`); su política solo autoriza `s3:GetObject` al servicio `cloudfront.amazonaws.com` con condición `AWS:SourceArn`.
- **Angular Deep-Linking:** `custom_error_response` traduce `403` y `404` a `200 /index.html` (`error_caching_min_ttl = 10`).
- **Certificado ACM en `us-east-1`:** `dns.tf` usa el alias `provider = aws.us-east-1` exigido por CloudFront y valida automáticamente vía CNAME en Route 53.

---

## 3. Operación Sin SSH ni Llaves Estáticas (SSM + OIDC)

**Objetivo:** Eliminar por completo llaves SSH (`.pem`) y `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` de GitHub Actions y del backend.

- **EC2 IAM Instance Profile (`iam.tf`):** Otorga a la instancia acceso directo a SSM Session Manager/RunCommand, lectura de Parameter Store (`/orbit/*`), lectura de ECR y operaciones S3 sobre el bucket de media.
- **Federación OIDC (`cicd_oidc.tf`):** Confía únicamente en `https://token.actions.githubusercontent.com` con `aud = sts.amazonaws.com` y `sub` restringido a `DRomothewriter/{Orbit-Backend,Orbit-Frontend,Orbit-IaC}`.

```mermaid
sequenceDiagram
    participant GHA as GitHub Actions (Backend / Frontend / IaC)
    participant STS as AWS STS (OIDC)
    participant AWS as ECR / S3 / CloudFront / SSM

    GHA->>STS: AssumeRoleWithWebIdentity (JWT sub=DRomothewriter/Orbit-*)
    STS-->>GHA: Credenciales temporales (sin access keys estáticas)
    GHA->>AWS: Push ECR / S3 Sync / CloudFront Invalidation / SSM RunCommand
```

---

## 4. Terminación TLS y Proxy WebSockets (`docker/`)

```mermaid
flowchart LR
    CLIENT["Browser / Client"] -->|"TCP 80 (ACME / 301)"| NGX["Nginx (network_mode: host)"]
    CLIENT -->|"TCP 443 (TLS 1.2/1.3 + HTTP/2)"| NGX
    NGX -->|"location / (60s timeout, 50M body)"| API["Backend HTTP 127.0.0.1:3000"]
    NGX -->|"location /socket.io/ (Upgrade, 86400s)"| WS["Backend Socket.IO 127.0.0.1:3000"]
    CERT["Certbot (renew cada 12h)"] -.->|"/etc/letsencrypt"| NGX
    CLIENT <-->|"UDP 10000-10100"| SFU["Mediasoup SFU (host)"]
```

---

## 5. Estrategia de Escalado (`SCALING_STRATEGY.md`)

| Criterio | Etapa 1 (Actual v1) | Etapa 2 (Vertical) | Etapa 3 (Horizontal HA) |
|---|---|---|---|
| **Cómputo** | 1x EC2 `t3.small` (Docker Compose) | 1x EC2 `c6i.large` / `c6i.xlarge` | Signaling en ECS Fargate/ASG + Media SFU en EC2 `c6in.xlarge` |
| **Balanceo** | Nginx local + Elastic IP | Nginx local | ALB (HTTP/WS + ACM) + NLB (UDP) |
| **Estado / Caché** | Memoria local Node.js | Memoria local Node.js | ElastiCache Redis (`socket.io-redis` + mapa de routers) |
| **Mediasoup** | Pool single-host | 1 worker por vCPU | Multi-nodo SFU con `PipeTransports` + Route 53 latency |
| **Capacidad Est.** | 100–300 concurrentes (~10–20 salas) | 500–1,500 streams simultáneos | 10,000+ usuarios concurrentes |
| **Costo Mensual Est.** | ~\$18–\$25 USD | ~\$45–\$90 USD | ~\$200–\$450 USD |
