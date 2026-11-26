# Infrastructure and Resources

Inventario exacto de recursos AWS definidos por archivo `.tf`, reglas de red, políticas IAM/OIDC, variables, outputs y contenedores de producción.

---

## 1. Dependencias entre Recursos y Proveedores

```mermaid
flowchart LR
    P1["Provider aws (us-east-2)"] --> STATE["backend_resources.tf (S3 State + DynamoDB)"]
    P1 --> NET["network.tf + security_groups.tf"]
    NET --> EC2["ec2.tf (Ubuntu 24.04 + EIP)"]
    P1 --> IAM["iam.tf (EC2 Instance Profile)"] --> EC2
    P1 --> MEDIA["media_storage.tf (S3 Media)"]
    P1 --> OIDC["cicd_oidc.tf (ECR + GitHub OIDC Role)"]

    P2["Provider aws.us-east-1"] --> ACM["dns.tf (ACM Cert + Route 53 Validation)"]
    ACM --> CF["frontend.tf (CloudFront + OAC + S3 Private)"]
    CF --> DNS["dns.tf (Route 53 A/Alias Records)"]
    EC2 --> DNS
```

---

## 2. Recursos AWS por Archivo `.tf`

| Archivo | Recursos / Data Sources Principales | Propósito |
|---|---|---|
| `backend_resources.tf` | `aws_s3_bucket.terraform_state` (`prevent_destroy = true`), versioning, `AES256`, public access block; `aws_dynamodb_table.terraform_locks` (`LockID`, `PAY_PER_REQUEST`) | Remote State cifrado y bloqueo de concurrencia |
| `network.tf` | `data.aws_vpc.default`, `data.aws_subnets.default_public` | Reutilización de Default VPC sin costo de NAT Gateway |
| `security_groups.tf` | `aws_security_group.backend_sg` | Firewall de entrada/salida para EC2 y Mediasoup |
| `iam.tf` | `aws_iam_role.backend_ec2_role`, `aws_iam_instance_profile.backend_instance_profile`, políticas `AmazonSSMManagedInstanceCore`, `parameter_store_read` (`/orbit/*`), `s3_media_access`, `AmazonEC2ContainerRegistryReadOnly` | Permisos de la instancia sin credenciales estáticas |
| `ec2.tf` | `data.aws_ami.ubuntu_24_04` (Canonical `099720109477`), `aws_instance.backend` (`gp3` 30 GiB cifrado, IMDSv2 `http_tokens=required`, `user_data.sh`), `aws_eip.backend_eip` | Cómputo del backend + IP pública estática |
| `media_storage.tf` | `aws_s3_bucket.media_storage`, `AES256`, CORS (`GET/PUT/POST/HEAD/DELETE`), política `s3:GetObject` pública controlada | Avatares e imágenes del chat |
| `frontend.tf` | `aws_s3_bucket.frontend_static` (100% privado), `aws_cloudfront_origin_access_control.frontend_oac`, `aws_cloudfront_distribution.frontend` (`TLSv1.2_2021`, `403/404 -> 200 /index.html`), bucket policy OAC | Hosting y CDN HTTPS de `Orbit-Frontend` |
| `dns.tf` | `data.aws_route53_zone.primary`, `aws_acm_certificate.frontend_cert` (`us-east-1`), validación DNS, `aws_route53_record.frontend` (Alias A) y `backend_api` (A `ttl=300`) | Dominios `orbit.diego-romo-dev.com` y `api.orbit.diego-romo-dev.com` |
| `cicd_oidc.tf` | `aws_ecr_repository.backend` (`scan_on_push = true`), lifecycle (retiene 5 imágenes), `aws_iam_openid_connect_provider.github_actions`, `aws_iam_role.github_actions`, `aws_iam_policy.github_actions_policy` | Registry Docker y federación OIDC para GitHub Actions |

---

## 3. Matriz de Puertos (`security_groups.tf`)

| Dirección | Protocolo | Puerto(s) | Origen / Destino | Uso |
|---|---|---|---|---|
| Ingress | TCP | `80` | `0.0.0.0/0` | Redirect HTTP → HTTPS y reto ACME HTTP-01 de Let's Encrypt |
| Ingress | TCP | `443` | `0.0.0.0/0` | Tráfico HTTPS (API REST y WSS `/socket.io/`) vía Nginx |
| Ingress | **UDP** | **`10000–10100`** | `0.0.0.0/0` | Tráfico multimedia WebRTC RTP/RTCP de Mediasoup |
| Ingress | TCP | `22` | `var.admin_ssh_cidr` | Dinámico; **deshabilitado por defecto** (`[]`) al usar AWS SSM |
| Egress | All (`-1`) | All | `0.0.0.0/0` | ECR, apt, SSM, Let's Encrypt, MongoDB Atlas y SMTP |

---

## 4. Permisos del Rol OIDC (`cicd_oidc.tf`)

| Statement | Acciones | Recurso |
|---|---|---|
| `AllowECRAuth` | `ecr:GetAuthorizationToken` | `*` |
| `AllowECRPushPull` | `PutImage`, `BatchGetImage`, `InitiateLayerUpload`, `UploadLayerPart`, `CompleteLayerUpload`, etc. | `aws_ecr_repository.backend` |
| `AllowFrontendS3Sync` | `s3:PutObject`, `GetObject`, `ListBucket`, `DeleteObject` | `aws_s3_bucket.frontend_static` |
| `AllowCloudFrontInvalidation` | `cloudfront:CreateInvalidation`, `GetInvalidation` | `aws_cloudfront_distribution.frontend` |
| `AllowSSMRunCommand` | `ssm:SendCommand` | `aws_instance.backend` y `AWS-RunShellScript` |
| `AllowSSMCommandStatus` | `ssm:GetCommandInvocation`, `ListCommandInvocations` | `*` |

---

## 5. Variables y Outputs Principales

| Variable (`variables.tf`) | Default | Descripción |
|---|---|---|
| `aws_region` / `environment` / `project_name` | `us-east-2` / `production` / `orbit` | Región primaria, entorno y prefijo |
| `instance_type` / `root_volume_size` | `t3.small` / `30` | Tipo EC2 y volumen EBS `gp3` (GiB) |
| `admin_ssh_cidr` | `[]` | CIDRs opcionales para SSH |
| `root_domain_name` / `frontend_subdomain` / `backend_subdomain` | `diego-romo-dev.com` / `orbit` / `api.orbit` | Construcción de FQDNs |
| `cors_allowed_origins` | `localhost:4200`, `orbitapp.dev`, `orbit.diego-romo-dev.com` | Orígenes CORS en S3 media |
| `github_org_or_user` / `github_repositories` | `DRomothewriter` / 3 repos Orbit | Alcance de confianza OIDC |
| `ecr_image_retention_count` | `5` | Límite de imágenes en ECR |

**Outputs clave (`outputs.tf`):** `backend_public_ip`, `backend_instance_id`, `frontend_url`, `api_url`, `frontend_bucket_name`, `cloudfront_distribution_id`, `media_bucket_name`, `ecr_repository_url`, `github_actions_role_arn`.

---

## 6. Orquestación en EC2 (`docker/docker-compose.prod.yml`)

| Servicio | Imagen | Red | Rol |
|---|---|---|---|
| `backend` (`orbit-backend`) | `${ECR_REGISTRY}/orbit-backend:${IMAGE_TAG:-latest}` | `host` | API REST + Socket.IO (`:3000`) + Mediasoup (`UDP 10000-10100`) |
| `nginx` (`orbit-nginx`) | `nginx:alpine` | `host` | TLS 1.2/1.3, `client_max_body_size 50M`, timeout WS `86400s` |
| `certbot` (`orbit-certbot`) | `certbot/certbot:latest` | default | Bucle `certbot renew` cada `12h` |
