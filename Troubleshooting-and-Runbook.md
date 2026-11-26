# Troubleshooting and Runbook

Guía operativa **Síntoma → Causa → Solución** para resolver fallos de Terraform, estado remoto, TLS y CI en `Orbit-IaC`.

---

## Estado Remoto y Drift

### `drift.yml` falla los lunes con `exit code 2`
- **Síntoma:** El workflow semanal `Terraform Drift Detection` falla y genera el artefacto `terraform-drift-report`.
- **Causa:** Un recurso en AWS fue modificado manualmente fuera de Terraform (Consola AWS / CLI) y difiere del estado en `s3://orbit-terraform-state-us-east-2`.
- **Solución:**
  1. Descarga `terraform-drift-report.txt` del run fallido e identifica los atributos modificados.
  2. Si el cambio fue intencional, incorpóralo en el archivo `.tf` correspondiente mediante PR `feature/* -> dev -> main`.
  3. Si fue accidental, re-aplica la configuración desde `release.yml` (con aprobación manual en `production`).

### Error `Error acquiring the state lock` en DynamoDB
- **Síntoma:** `terraform plan` o `apply` falla indicando que `orbit-terraform-locks` tiene un lock activo.
- **Causa:** Una ejecución previa de Terraform se interrumpió abruptamente o sigue corriendo en paralelo.
- **Solución:**
  1. Confirma en GitHub Actions que no haya otro run activo en el grupo `orbit-iac-production`.
  2. Solo si confirmas que no hay ningún proceso activo, libera el lock con el `Lock ID` mostrado en el error:
     ```bash
     terraform force-unlock <LOCK_ID>
     ```

---

## CI/CD y Seguridad

### `ci-dev.yml` falla en State Guard
- **Síntoma:** El job `Validate Branch, State Guard & Terraform` falla reportando archivos prohibidos.
- **Causa:** Se agregó al índice de Git un archivo `*.tfstate`, `*.tfstate.backup` o `terraform.tfvars` (no `.example`).
- **Solución:** Remuévelo del tracking sin borrarlo localmente y verifica `.gitignore`:
  ```bash
  git rm --cached terraform.tfstate terraform.tfstate.backup terraform.tfvars
  ```

### Trivy o Snyk reportan hallazgos conocidos del diseño v1
- **Síntoma:** Un escaneo local marca alertas sobre SSE-S3 (`AES256`), CloudFront sin WAF, ECR mutable o bucket de media público.
- **Causa:** El escáner no cargó `.trivyignore` o `.snyk`, o se introdujo un recurso nuevo sin justificación.
- **Solución:**
  - Ejecuta Trivy respetando `.trivyignore` (`trivy config --ignorefile .trivyignore .`).
  - Nunca silencies vulnerabilidades reales; solo documenta excepciones arquitectónicas justificadas con fecha de expiración.

---

## Producción en EC2, TLS y CloudFront

### `init-ssl.sh` falla al emitir el certificado Let's Encrypt
- **Síntoma:** Certbot falla en el reto HTTP-01 para `api.orbit.diego-romo-dev.com`.
- **Causa:** El registro `A` en Route 53 aún no apunta a la Elastic IP actual, o el puerto TCP `80` no está abierto/escuchando en Nginx.
- **Solución:** Verifica `dig +short api.orbit.diego-romo-dev.com` contra `terraform output backend_public_ip`, confirma TCP `80` en `backend_sg` y vuelve a ejecutar `bash /opt/orbit/scripts/init-ssl.sh`.

### Rutas directas de Angular (`/home/friends`) devuelven `403` o `404` en CloudFront
- **Síntoma:** Recargar una subruta en `https://orbit.diego-romo-dev.com` muestra error XML de S3.
- **Causa:** Faltan las reglas `custom_error_response` (`403 -> 200 /index.html` y `404 -> 200 /index.html`) o hay caché desactualizada tras un deploy.
- **Solución:** Verifica `frontend.tf` y ejecuta una invalidación de caché en CloudFront (`/*`).
