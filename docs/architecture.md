# Arquitectura técnica de SelloQR

## Vista de contexto (C4 Nivel 1)

```mermaid
flowchart TB
    Gestoria[Gestoría / Pyme / Autónomo]
    AEAT[AEAT - Agencia Tributaria<br/>Verificación QR fiscal]
    StripeExt[Stripe<br/>Cobros y suscripciones]
    EmailProvider[Proveedor de email transaccional]

    SelloQR[SelloQR<br/>Plataforma adaptación VERI*FACTU]

    Gestoria -->|Sube PDFs, descarga sellados| SelloQR
    SelloQR -->|Webhook pagos| StripeExt
    SelloQR -->|Email notificaciones| EmailProvider
    SelloQR -.->|Verificación QR<br/>roadmap producción| AEAT
```

## Vista de contenedores (C4 Nivel 2)

```mermaid
flowchart LR
    User[Usuario]

    subgraph Frontend
        FE[React 18 SPA<br/>TypeScript]
    end

    subgraph Backend
        API[FastAPI<br/>Python 3.12]
        Worker[Background Workers<br/>Async tasks]
    end

    subgraph DataLayer["Data Layer"]
        DB[(PostgreSQL 15<br/>tenant-isolated)]
        Cache[(Redis 7<br/>rate limit + cache)]
        Storage[(MinIO<br/>S3-compatible)]
    end

    subgraph External
        Stripe[Stripe API]
        Email[Email Provider]
        OTel[OpenTelemetry<br/>Collector]
    end

    User -->|HTTPS| FE
    FE -->|REST + JWT cookies| API
    API --> DB
    API --> Cache
    API --> Storage
    API --> Stripe
    API --> Email
    API --> OTel
    Worker --> DB
    Worker --> Storage
    Worker --> OTel
```

## Componentes clave del backend

- **Auth service**: Argon2id + JWT con rotación de refresh tokens, cookies HttpOnly, lockout configurable.
- **Tenant isolation layer**: middleware que enforced `tenant_id` en cada query. Tests de invariantes automatizados.
- **Invoice FSM**: máquina de estados con transiciones controladas. Estado `emitted` es terminal e inmutable.
- **QR generation**: generador del doble QR (tributario HMAC-SHA256 + pago Stripe dinámico).
- **PDF service**: PyMuPDF + Pillow para parsing, validación y sellado de PDFs.
- **OCR pipeline**: multi-backend con confianza medida por documento (anti-pattern hardcoded confidence eliminado por ADR interna).
- **Audit log**: append-only con hash chain SHA256, exportable para auditoría AEAT.
- **Webhooks Stripe**: handler idempotente con deduplicación por `event_id`, retries con backoff.
- **Field encryption**: AES-256 Fernet sobre campos sensibles en BD.

## Decisiones arquitectónicas clave (selección pública)

El producto mantiene un registro de 50+ ADRs versionadas. Selección representativa:

| ADR | Decisión | Motivo |
|-----|----------|--------|
| Field encryption AES-256 Fernet | Cifrado at-rest de campos sensibles | RGPD + breach minimization |
| Multi-tenancy isolation | Aislamiento por `tenant_id` enforced + tests de invariantes | Caso gestoría con N clientes |
| Invoice FSM immutability | Estado `emitted` es terminal | RD 1007/2023 |
| QR fiscal AEAT HMAC | HMAC-SHA256 sobre payload fiscal | Verificabilidad y autenticidad |
| PostgreSQL primary | RDBMS sobre NoSQL | Transacciones ACID para fiscal |
| OTel observability | OpenTelemetry para traces/metrics/logs | Estándar abierto, multi-vendor |
| Argon2id auth | Hashing Argon2id + lockout | OWASP recomendación 2024+ |
| S3-compatible storage | MinIO local, S3 productivo | Portabilidad cloud |
| Docker Compose deploy | Stack reproducible en 5 min | Onboarding cliente sencillo |
| SLI/SLO + error budget | Política de error budget para producción | Disciplina SRE |
| HttpOnly cookie auth | Migración de Bearer header a cookie HttpOnly | Mitigación XSS |
| Refresh token rotation | Rotación de refresh tokens | Mitigación token theft |
| Payment field encryption | Campos pago cifrados separadamente | PCI scope reduction |

## Patrones aplicados

- **Multi-tenancy con `tenant_id`**: aislamiento estricto, tests de invariantes automatizados que prueban ausencia de fugas.
- **Saga + Outbox**: para operaciones que cruzan transacciones (sellado + notificación + audit).
- **Idempotencia**: en webhooks Stripe y endpoints de mutación crítica.
- **FSM (Finite State Machine)**: para el ciclo de vida de la factura, con transiciones explícitas y estados terminales.
- **Hash chain auditable**: cada audit event referencia el anterior por hash.
- **Defense in depth**: cifrado at-rest + en tránsito (TLS), Argon2id + JWT rotación + cookies HttpOnly, rate limiting Redis, validación entrada estricta, headers de seguridad.

## Calidad y proceso

- **CI/CD**: GitHub Actions con Semgrep SAST (`p/python`, `p/owasp-top-ten`), Bandit, detect-secrets baseline, pytest backend completo, npm test frontend, compliance lint.
- **Pre-commit hooks**: ruff (lint+format), Bandit, detect-secrets, custom code-health checks, invariant tests on push.
- **Gates pre-merge**: tests passing, no broad exceptions, no print statements, eslint + prettier frontend.
- **Threat modeling**: STRIDE aplicado y documentado.
- **Compliance audit**: VERI\*FACTU MVP auditado, RGPD checklist completa.

## Despliegue

- **Stack reproducible**: `docker-compose up -d` levanta API + DB + Redis + MinIO + observabilidad en local.
- **Migraciones**: Alembic con upgrade automatizado.
- **Staging**: VPS dedicado con TLS + backups diarios + restore tests periódicos.
- **Producción**: configurable a cloud provider (AWS / Hetzner / GCP) con misma stack.

## Observabilidad

- **Traces**: OpenTelemetry distribuido en endpoints críticos.
- **Metrics**: golden signals (latency, traffic, errors, saturation) por endpoint.
- **Logs**: estructurados (JSON) con correlación por trace_id.
- **Dashboards**: SLI/SLO con error budget en panel operativo.
- **Alerts**: configurados sobre violaciones de SLO y golden signals.
