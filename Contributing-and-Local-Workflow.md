# Contributing and Local Workflow

Guía diaria para evolucionar la infraestructura de Orbit, ejecutar pruebas locales sin credenciales AWS y cumplir todos los gates de CI.

---

## Estrategia de Ramas

Los cambios se integran en `dev`, se validan en `security-main.yml` al pasar a `main` y solo se aplican a AWS mediante un Release aprobado.

```mermaid
gitGraph
    commit id: "v1.0.0"
    branch dev
    checkout dev
    branch feature/add-alarm
    checkout feature/add-alarm
    commit id: "feat: terraform resource"
    checkout dev
    merge feature/add-alarm id: "PR -> dev (ci-dev.yml)"
    checkout main
    merge dev id: "PR dev -> main (security-main.yml, no apply)" tag: "v1.0.1"
```

- **Reglas clave:** Nunca commitear `*.tfstate`, `*.tfstate.backup` ni `terraform.tfvars` (bloqueado automáticamente por `ci-dev.yml`).
- **Prefijos recomendados:** `feature/*`, `fix/*`, `bug/*`, `docs/*`, `chore/*`, `refactor/*`, `test/*`.

---

## Setup Local Rápido

### Prerrequisitos
- Terraform CLI `>= 1.5.0`.
- Node.js `22+` (para `tests/security.workflows.test.js`).
- AWS CLI v2 configurado (`aws sts get-caller-identity`) solo si vas a ejecutar `plan` / `apply` real.

### Bootstrap Inicial de Remote State (solo la primera vez)
```bash
# 1. Inicializar sin backend remoto y crear terraform.tfvars local
terraform init -backend=false
cp terraform.tfvars.example terraform.tfvars

# 2. Crear bucket S3 de state y tabla DynamoDB de locks
terraform apply \
  -target=aws_s3_bucket.terraform_state \
  -target=aws_s3_bucket_versioning.terraform_state_versioning \
  -target=aws_s3_bucket_server_side_encryption_configuration.terraform_state_encryption \
  -target=aws_s3_bucket_public_access_block.terraform_state_public_access \
  -target=aws_dynamodb_table.terraform_locks

# 3. Migrar el estado local hacia S3 (confirmar con "yes")
terraform init -migrate-state
```

### Bootstrap TLS en EC2 (primera vez en el servidor)
```bash
# En /opt/orbit sobre la instancia EC2 (vía AWS SSM)
cp docker/.env.production.template /opt/orbit/.env.production
# Completar MONGO_URI, JWT_SECRET, MEDIASOUP_ANNOUNCED_IP, etc.
bash /opt/orbit/scripts/init-ssl.sh
```

---

## Checklist Obligatorio Antes de Abrir un PR

Todos los comandos están verificados contra `README.md` y `.github/workflows/`:

| Comando | Qué valida | Cuándo correrlo |
|---|---|---|
| `terraform fmt -check -recursive` | Formato estándar HCL en todos los `.tf` | Antes de cada PR a `dev` |
| `terraform init -backend=false && terraform validate` | Sintaxis y referencias válidas sin requerir AWS | Antes de cada PR a `dev` |
| `terraform test` | Ejecuta los 12 tests nativos en `tests/infrastructure.tftest.hcl` con mocks | Al modificar cualquier archivo `.tf` |
| `node --test tests/security.workflows.test.js` | Valida workflows, rulesets, `.tflint.hcl`, `.coderabbit.yaml` y políticas | Al modificar `.github/`, configs o scripts |
| `tflint --init && tflint` | Reglas de calidad y mejores prácticas AWS (`v0.35.0`) | Antes de abrir PR a `dev` |
| `terraform plan` | Previsualiza cambios reales contra AWS (requiere credenciales válidas) | Antes de promover cambios críticos a `main` |
