<p align="center">
  <img src="assets/branding/sello-qr-og.png" alt="SelloQR — Sellado fiscal de facturas con doble QR" width="800" />
</p>

# SelloQR

**Sistema SaaS multi-tenant de compliance fiscal con doble QR (AEAT tributario + Stripe pago), audit trail criptográfico append-only, FSM de inmutabilidad fiscal y observabilidad propia con Guardian custom. En producción contra AEAT real bajo RD 1007/2023 (VERI\*FACTU).**

[![Status](https://img.shields.io/badge/status-producci%C3%B3n%20AEAT%20real-brightgreen.svg)](#estado)
[![Compliance](https://img.shields.io/badge/compliance-RD%201007%2F2023-blue.svg)](#compliance)
[![Role](https://img.shields.io/badge/role-B2B%20Delivery%20Engineer%20%C2%B7%20AI%2FAutomation-blueviolet.svg)](#contacto)
[![ADRs](https://img.shields.io/badge/ADRs-110%2B%20versionadas-orange.svg)](#decisiones-arquitectónicas-seleccionadas)
[![Tests](https://img.shields.io/badge/tests-6000%2B-success.svg)](#estado)
[![Engineering Doctrine](https://img.shields.io/badge/engineering%20doctrine-12%20protocols%20%C2%B7%2045%2B%20files-9cf.svg)](#sistema-operativo-de-ingeniería-aplicado)
[![Stack](https://img.shields.io/badge/stack-FastAPI%20%7C%20React%20%7C%20PostgreSQL-informational.svg)](#stack-técnico)

> **Para clientes B2B / fractional CTO** — sistema SaaS multi-tenant en producción contra AEAT real (RD 1007/2023), con audit trail criptográfico append-only, FSM de inmutabilidad fiscal, observabilidad propia con Guardian custom, GDPR + LOPDGDD. Disciplina de delivery institucional con runbooks, postmortems y certificación FNMT activa.
>
> **Para founding / staff AI roles** — 110+ ADRs versionadas, 6 000+ tests, 0 fugas cross-tenant en suite de invariantes, OCR multi-backend con confianza ≥ 96 %, alertas de dependencias priorizadas por exposición, DAST mandatory en staging, observabilidad funcional con E2E canaries.

<table>
<tr>
<td align="center" width="33%"><sub>PRODUCCIÓN AEAT REAL</sub><br/><b>RD 1007/2023</b><br/><sub>VeriFactu activo · certificado FNMT</sub></td>
<td align="center" width="33%"><sub>DECISIONES + TESTS</sub><br/><b>110+ ADRs · 6 000+ tests</b><br/><sub>backend y frontend</sub></td>
<td align="center" width="33%"><sub>MULTI-TENANT ISOLATION</sub><br/><b>0 fugas cross-tenant</b><br/><sub>suite de invariantes automatizada</sub></td>
</tr>
</table>

---

## El problema

La normativa **VERI\*FACTU (RD 1007/2023)** obliga a empresas y autónomos en España a emitir facturas con sello fiscal verificable por la AEAT. El calendario se ha movido: tras el aplazamiento publicado en el BOE en noviembre de 2026, el plazo vigente para que los obligados tengan adaptados sus sistemas es el **6 de octubre de 2028**. Los plazos anteriores (2026 y 2027) ya no aplican. SelloQR adaptó su web y su material al nuevo plazo el mismo mes de la publicación.

La mayoría de pymes y autónomos se encuentran con dos opciones malas:

1. **Reemplazar su ERP/sistema actual** por una solución certificada (coste alto, fricción operativa, riesgo de migración).
2. **Esperar al último momento** (riesgo regulatorio, sanciones AEAT, urgencia técnica).

---

## La solución

SelloQR permite a una empresa o gestoría **adaptar sus facturas existentes** al estándar VERI\*FACTU **sin reemplazar su ERP**:

1. Sube la factura en PDF.
2. SelloQR la sella con **doble QR**:
   - **QR Tributario**: verificable contra la AEAT. Integración real en producción; las cuentas nuevas empiezan en un entorno de pruebas aislado y pasan a envío real al activarse.
   - **QR de Pago**: enlace de cobro inmediato vía Stripe.
3. La factura sellada queda **inmutable y trazable** según RD 1007/2023.

Resultado: cumplimiento legal + valor añadido (cobro acelerado) + cero cambios en el flujo del cliente.

---

## Ejemplo visual — antes y después

| Factura original | Factura sellada con doble QR |
|---|---|
| <img src="assets/examples/factura_limpia.webp" alt="Factura original sin sellar" width="380" /> | <img src="assets/examples/factura_stamped.webp" alt="Factura sellada con doble QR fiscal y de pago" width="380" /> |
| PDF estándar emitido por el ERP del cliente. | Misma factura + QR tributario (verificable AEAT) + QR de pago (Stripe) + sello de inmutabilidad. |

---

## Funcionalidades principales

### Core fiscal
- Upload de facturas PDF con validación robusta (rechaza PDFs corruptos, encriptados o sin estructura válida).
- Generación de doble QR (tributario + pago) en una sola factura.
- Inmutabilidad estructural: una vez emitida, la factura no puede modificarse (compliance RD 1007/2023).
- Hash fiscal HMAC-SHA256 con verificación integral.
- Cadena fiscal verificable: cada factura referencia la anterior por hash.

### Multi-tenancy
- Una cuenta gestiona múltiples empresas (caso gestoría con N clientes).
- Aislamiento estricto de datos por `tenant_id` en cada query.
- Tests de invariantes automatizados que validan ausencia de fugas cross-tenant.

### Compliance y auditoría
- Audit trail append-only con timestamps y hashing SHA256.
- Retención automatizada con backups diarios (7 días local, configurable a S3).
- Cifrado de campos sensibles en base de datos (AES-256 Fernet).
- Cookies HttpOnly + rotación de refresh tokens.
- Cumplimiento GDPR (PII redaction, derecho al borrado, breach notification procedure).

### Pagos
- Integración Stripe con webhooks idempotentes.
- QR de pago dinámico embebido en la factura.
- Suscripciones y pay-as-you-go.

### Observabilidad
- Stack OpenTelemetry (traces + metrics + logs).
- SLI/SLO definidos con error budget policy.
- Dashboards y golden signals para producción.

---

## El producto en acción

<p align="center"><img src="assets/screenshots/01-landing-hero.png" alt="Landing de selloqr.com" width="800" /></p>

<table>
<tr>
<td align="center" width="50%"><img src="assets/screenshots/05-dashboard-fiscal.png" alt="Dashboard fiscal" /><br/><sub><b>Dashboard fiscal multi-tenant</b><br/>DSO, cumplimiento de sellado, cartera, desglose trimestral.</sub></td>
<td align="center" width="50%"><img src="assets/screenshots/06-analytics.png" alt="Analytics de QRs y fiscal" /><br/><sub><b>Analytics &amp; SLOs</b><br/>Producción y verificación de QRs, evolución fiscal por trimestre.</sub></td>
</tr>
<tr>
<td align="center"><img src="assets/screenshots/03-automation.png" alt="Automatización" /><br/><sub><b>Automatización alto volumen</b><br/>Subida masiva, buzón email inteligente, Excel/CSV import, panel gestoría.</sub></td>
<td align="center"><img src="assets/screenshots/04-multi-tenant-panel.png" alt="Panel gestorías" /><br/><sub><b>Panel especializado gestorías</b><br/>Multi-tenant + API + VeriFactu con aislamiento estricto entre clientes.</sub></td>
</tr>
<tr>
<td align="center"><img src="assets/screenshots/07-invoices-list.png" alt="Listado de facturas" /><br/><sub><b>Listado de facturas</b><br/>Estados sellada / emitida / anulada con acciones (PDF, compartir, email).</sub></td>
<td align="center"><img src="assets/screenshots/02-pricing.png" alt="Planes y precios" /><br/><sub><b>Planes y precios</b><br/>Pago por uso, Starter, Pro, API. Sin permanencia.</sub></td>
</tr>
</table>

> **Descarga una [factura de ejemplo en PDF](samples/factura_QR_prueba.pdf)** con doble QR (QR Fiscal AEAT + QR de cobro). Marcada visiblemente como prueba; no válida fiscalmente. Generada con datos sintéticos.

*Capturas de [selloqr.com](https://selloqr.com) — entorno demo con datos sintéticos.*

---

## Stack técnico

| Capa | Tecnología |
|------|-----------|
| Backend API | Python 3.12 + FastAPI 0.110 |
| Frontend | React 18 + TypeScript |
| Base de datos | PostgreSQL 15 |
| Cache + rate limiting | Redis 7 |
| Storage S3-compatible | MinIO |
| Procesamiento PDF | PyMuPDF + Pillow |
| OCR (pipeline) | Multi-backend con confianza medida por documento |
| Auth | Argon2id + JWT con rotación de refresh tokens |
| Pagos | Stripe |
| Cifrado at-rest | AES-256 Fernet (cryptography) |
| Observabilidad | OpenTelemetry (OTel) |
| Deploy | Docker Compose + VPS |
| CI/CD | GitHub Actions + Semgrep SAST + Bandit + detect-secrets |

---

## Arquitectura

Documentada con notación **C4**. Dos niveles visibles aquí (Context + Container); detalles internos de componente en repo privado.

### Nivel 1 — Contexto (actores y sistemas externos)

```mermaid
flowchart TB
    subgraph ext["External Systems"]
        AEAT["AEAT<br/>Agencia Tributaria<br/>VERI*FACTU producción"]
        STRIPE["Stripe<br/>Pagos + suscripciones"]
        BREVO["Brevo / SMTP<br/>Email transaccional"]
    end

    subgraph actors["Actors"]
        USER["Usuario<br/>(pyme / autónomo)"]
        CLIENT["Cliente del Tenant<br/>(paga vía QR)"]
        AUDITOR["Inspector AEAT<br/>(verifica vía QR fiscal)"]
        PARTNER["Gestoría / Partner<br/>(multi-cliente)"]
    end

    SELLOQR["SelloQR<br/>Plataforma SaaS<br/>Sellado fiscal QR<br/>RD 1007/2023"]

    USER -->|"Sube PDF<br/>Descarga sellado"| SELLOQR
    CLIENT -->|"Escanea QR pago<br/>Paga factura"| SELLOQR
    AUDITOR -->|"Escanea QR fiscal<br/>Verifica"| SELLOQR
    PARTNER -->|"Gestiona clientes<br/>White-label"| SELLOQR

    SELLOQR -->|"Registra factura<br/>VeriFactu producción"| AEAT
    SELLOQR -->|"Crea checkout<br/>Recibe webhooks"| STRIPE
    SELLOQR -->|"Envia emails<br/>Notificaciones"| BREVO

    classDef system fill:#2962FF,stroke:#1E88E5,color:white
    classDef external fill:#00C853,stroke:#00E676,color:white
    classDef actor fill:#757575,stroke:#9E9E9E,color:white
    class SELLOQR system
    class AEAT,STRIPE,BREVO external
    class USER,CLIENT,AUDITOR,PARTNER actor
```

### Nivel 2 — Contenedores (web + API + data + observabilidad)

```mermaid
flowchart TB
    subgraph boundary["SelloQR Platform"]
        subgraph web["Web Tier"]
            FE["Frontend<br/>React 18 + Vite<br/>TypeScript + shadcn/ui"]
        end
        subgraph api["API Tier"]
            API["qr_api<br/>FastAPI 0.115<br/>Python 3.12"]
            WATCHER["Watcher<br/>Carpeta vigilada<br/>(ingesta automática)"]
        end
        subgraph data["Data Tier"]
            PG[("PostgreSQL 15<br/>Alembic migrations")]
            REDIS[("Redis 7<br/>Cache + rate limit + sessions")]
            MINIO[("MinIO<br/>S3-compatible<br/>PDFs storage")]
        end
        subgraph observability["Observability"]
            OTEL["OTEL Collector<br/>Traces · Metrics · Logs"]
            PROM["Prometheus<br/>30d retention"]
            LOKI["Loki<br/>Log aggregation"]
            JAEGER["Jaeger<br/>Distributed tracing"]
            GRAFANA["Grafana<br/>Dashboards"]
            ALERT["Alertmanager"]
            UPTIME["Uptime Kuma<br/>(Guardian)"]
        end
    end

    subgraph external["External"]
        USER["Usuario"]
        STRIPE["Stripe"]
        AEAT["AEAT"]
    end

    USER -->|HTTPS| FE
    FE -->|REST/JSON| API
    API -->|SQL| PG
    API -->|Cache/Queue| REDIS
    API -->|S3 API| MINIO
    API -->|OTLP| OTEL
    WATCHER -->|HTTP| API
    API -->|REST| STRIPE
    API -->|SOAP/REST| AEAT
    STRIPE -->|Webhooks| API
    OTEL -->|Remote write| PROM
    OTEL -->|Push| LOKI
    OTEL -->|Spans| JAEGER
    GRAFANA -->|Query| PROM
    GRAFANA -->|Query| LOKI
    GRAFANA -->|Query| JAEGER
    PROM -->|Alerts| ALERT
    UPTIME -->|Health check| API
    UPTIME -->|TCP check| PG
    UPTIME -->|TCP check| REDIS

    classDef webapp fill:#2962FF,stroke:#1E88E5,color:white
    classDef service fill:#7C4DFF,stroke:#651FFF,color:white
    classDef database fill:#FF6D00,stroke:#FF9100,color:white
    classDef monitoring fill:#00BFA5,stroke:#1DE9B6,color:white
    classDef external fill:#757575,stroke:#9E9E9E,color:white
    class FE webapp
    class API,WATCHER service
    class PG,REDIS,MINIO database
    class OTEL,PROM,LOKI,JAEGER,GRAFANA,ALERT,UPTIME monitoring
    class USER,STRIPE,AEAT external
```

**Detalles arquitectónicos**:
- Multi-tenancy estricta con aislamiento por `tenant_id` enforced a nivel de query y por tests de invariantes (ADR-0002).
- Audit log append-only con hash chain verificable (ADR-0057).
- Webhooks Stripe idempotentes con deduplicación por `event_id`.
- Patrones Saga + Outbox para consistencia eventual en operaciones críticas (ADR-0011).
- Observabilidad propia tipo **Guardian Hybrid** (ADR-0021): health checks + incident bundle asistido por IA + Uptime Kuma — sin pagar suscripción a Datadog / NewRelic.

Documentación detallada: [docs/architecture.md](docs/architecture.md).

---

## Decisiones arquitectónicas seleccionadas

El proyecto mantiene **110+ ADRs versionadas** en el repositorio privado. Cinco que ejemplifican el criterio aplicado:

| ADR | Decisión | Por qué importa |
|---|---|---|
| **ADR-0002** | Multi-tenancy via `tenant_id` con filtrado obligatorio en queries + dependency `get_current_tenant()` | Modelo fundamental. Alternativas evaluadas y descartadas con razón: DB-per-tenant (coste operacional O(n)), Schema-per-tenant (límite de pools), RLS Postgres (debugging difícil). RLS queda como segunda capa de defensa en roadmap. |
| **ADR-0003** | FSM explícito de inmutabilidad fiscal: facturas en estado `emitted` no son modificables | Compliance RD 1007/2023 requiere inmutabilidad. Resuelto como máquina de estados con invariantes verificados por test suite, no como "convención de equipo". |
| **ADR-0006** | Stack único de observabilidad OpenTelemetry (traces + metrics + logs) | Standard transversal evita fragmentación. Backends intercambiables (Prometheus / Loki / Jaeger / Grafana / Alertmanager). Vendor-lock minimizado. |
| **ADR-0021** | **Guardian Hybrid**: sistema de monitoreo propio en vez de Datadog / NewRelic | `daily_check.sh` (16+ health checks) + `collect_incident.sh` (bundle `.tgz` para diagnóstico asistido por IA) + Uptime Kuma + cron jobs + alertas email vía SMTP. Coste ≈ 0 €/mes vs. suscripción enterprise ≈ 300 €/mes. Apropiado para fase actual; observabilidad enterprise sigue disponible vía OTel cuando escale. |
| **ADR-0066** | DAST obligatorio en staging como gate bloqueante pre-producción | Complementario a SAST (Semgrep + Bandit + detect-secrets en CI). Define responsible disclosure policy. |

(El resto de ADRs cubren auth, cifrado, pagos, observabilidad fina, GDPR, supply-chain security, entitlements, gestoría multi-cliente, runbooks operativos, etc. No se publican individualmente para preservar IP, pero la metodología es replicable.)

---

## Retos técnicos resueltos

Selección de seis incidentes / decisiones cripto-sistémicas resueltas durante el proyecto. Documentados con causa raíz, fix y lecciones — disponibles como postmortems formales en el repositorio privado.

### 1. Multi-tenancy bypass via batch upload (resuelto 2026-01-05)

- **Síntoma**: admin selecciona Tenant A en selector, sube facturas → aparecen en Tenant B.
- **Causa raíz**: `tenantId` declarado como `const` (immutable snapshot del JWT). No reflejaba cambios del selector.
- **Fix**: migrar a `useState` + actualización en cambio de selector. Tests de invariantes cross-tenant añadidos a la suite.
- **Lección**: estado mutable vs. inmutable en client-side cuando hay context switching. ADR-0002 actualizado con la enseñanza.

### 2. Cascada P1 de 3 bugs mismo patrón (resuelto 2026-05-13)

- **Síntoma triple**: PDFs cliente perdidos en rebuild + audit trail GDPR perdido + webhook router Stripe no montado (eventos `refund` / `dispute` perdidos silenciosamente).
- **Causa raíz común**: `os.makedirs()` al import-time sobre filesystem read-only del container.
- **Fix unificado**: env vars `INVOICES_DATA_DIR` + `AUDIT_DIR` + lazy mkdir + fallback **NO silencioso**. 4 tests de integración nuevos.
- **Lección**: side-effects al import son anti-patrón sistémico en entornos efímeros. El postmortem identificó el patrón y se aplicó fix preventivo a `DATA_DIR` antes de que causara la tercera caída.

### 3. Email deliverability incident con diagnóstico de 5 hipótesis (resuelto 2026-05-14)

- **Síntoma**: 25 emails B2B caen en pestaña *Promociones* de Gmail.
- **Diagnóstico estructurado**: H1 sender new + H2 volumen primer día + H3 HTML elaborado + H4 Brevo infra marketing + **H5 imagen 1.5 MB** (no en hipótesis original).
- **Fix**: Pillow `optimize=True` → asset reducido **182×** (1.5 MB → 8.5 KB) + CID inline attachment + 11 gates GATE-01..GATE-11 establecidos como política.
- **Lección**: mismo rigor de ingeniería aplicado a outreach comercial. Formalizado en ADR-0081.

### 4. PyCrypto → cryptography migration con verificación retrocompatible (ADR-0020)

- **Contexto**: librería `pycrypto` descontinuada con CVEs sin parche.
- **Riesgo**: datos AES-256 Fernet existentes en producción no descifrables tras la migración.
- **Fix**: migración a `cryptography` con suite E2E que verifica `decrypt(legacy_pycrypto_blob) == decrypt(new_cryptography_blob)` sobre fixtures congelados. Cero downtime.
- **Lección**: cualquier migración de crypto en producción requiere oracle test sobre datos reales encriptados antes del cutover.

### 5. JWT en localStorage → HttpOnly cookies cross-subdomain (3 ADRs encadenadas: 0031 + 0035 + 0040)

- **Contexto**: token en `localStorage` vulnerable a XSS.
- **Cambio sistémico**: HttpOnly cookies + refresh token rotation + CSRF tokens + configuración cross-subdomain (`.selloqr.com` para staging y producción).
- **Resolución multi-ADR**: cada decisión derivó un nuevo problema (persistencia de sesión, refresh seguro, CSRF, cross-subdomain). Encadenamiento documentado.
- **Lección**: cambios de seguridad rara vez son atómicos; documentar la cadena evita regresiones.

### 6. QR AEAT 4-params strict compliance (ADR-0051 + ADR-0053 + ADR-0061)

- **Contexto**: namespace AEAT mal alineado en payloads VeriFactu iniciales.
- **Diagnóstico**: tests de la cadena fiscal (ADR-0018) detectaron desviación de namespace antes del cutover a producción real.
- **Fix**: hardening con `strict=true` por defecto, namespace `https://www2.agenciatributaria.gob.es/...` alineado al spec oficial, validación de los 4 parámetros obligatorios.
- **Lección**: el contrato con AEAT no perdona; los tests de cadena fiscal previenen incidentes de producción con la AEAT real.

---

## Escala y operación

| Dimensión | Valor actual | Notas |
|---|---|---|
| **Infraestructura** | Hetzner VPS Cloud (tier inicial entry-level) + Docker Compose + Caddy reverse proxy con HTTPS automático Let's Encrypt | Stack diseñado para escalar verticalmente primero (tiers superiores del mismo proveedor) y horizontalmente con migración a cloud provider sin cambio de imágenes Docker. |
| **Coste mensual stack core** | ≈ 5 €/mes VPS + 0 € observabilidad (Guardian custom) | Comparativa: stack equivalente Datadog / NewRelic ≈ 300 €/mes. ROI doctrinal explícito en ADR-0021. |
| **SLOs definidos** | API availability target con error budget policy. Latency thresholds: 500 ms (endpoints normales), 5 000 ms (OCR / parsing), 200 ms (verificación pública QR — UX crítica para scanners) | Documentados según método Google SRE. SLIs por flujo (Upload → Parse → Emit → Stamp) y por servicio (API · Verificación pública · Pagos). |
| **Multi-tenant isolation** | 0 fugas detectadas en suite de invariantes cross-tenant | Tabla por tabla: `invoices`, `invoice_events`, `invoice_audit_logs`, `partners`, `payment_transactions`, `api_keys`, `webhook_endpoints`. Índices compuestos `(tenant_id, ...)` obligatorios. |
| **Cumplimiento backups** | Diario automatizado + verificación de antigüedad < 26 h por Guardian | Backup falla → daily check pasa a estado `FAILED` → alerta email automática. |
| **Tiempo de adaptación cliente** | < 2 minutos del primer PDF a factura sellada | Pipeline OCR multi-backend con confianza por documento. Validación robusta rechaza PDFs corruptos / encriptados antes del sello. |
| **Cuenta demo viva** | 30 facturas + 7 clientes sintéticos, accesible desde la landing | Permite a un visitante experimentar el producto sin onboarding. |
| **Dependencias** | Dependabot activo; alertas priorizadas por exposición y desplegadas con verificación y vuelta atrás | Política de mantenimiento activo + supply-chain security (ADR-0068). |

---

## Resultados

Métricas representativas del entorno operativo:

- **Tiempo de adaptación cliente**: < 2 minutos del primer PDF a factura sellada.
- **Procesamiento batch**: pipeline OCR con confianza medida por documento + paralelismo `asyncio.Semaphore(4)` + timeout por item.
- **Latencia objetivo**: 500 ms endpoints normales · 200 ms verificación pública (UX scanners) · 5 000 ms OCR / parsing.
- **Inmutabilidad verificada**: 100 % de facturas con status `emitted` cumplen invariante de no-modificación (FSM enforced + test suite automatizado).
- **Multi-tenancy isolation**: 0 fugas en suite de invariantes cross-tenant.
- **110+ ADRs versionadas** + **6 000+ tests**.

Detalle operacional: ver sección [Escala y operación](#escala-y-operación). Métricas absolutas adicionales (facturas procesadas, ingresos, clientes activos): bajo NDA en demos guiadas.

---

## Novedades (septiembre-diciembre 2026)

- **Aplazamiento de VeriFactu absorbido en días**: al publicarse en el BOE el nuevo plazo (6 de octubre de 2028), la web y el material se corrigieron y el despliegue se verificó por efecto (artículo, páginas de gestorías, RSS y título de la portada), sin mover el backend.
- **Página pública de pago blindada**: los datos de cobro que ve el pagador (cuenta, beneficiario y concepto) salen solo del servidor, nunca de parámetros del enlace. Los tests se vieron en rojo antes del cambio y una sonda de efecto pasó de rojo a verde en los seis casos; la sonda se validó también con la API caída, donde debe responder «indeterminado» y nunca «verde».
- **Plan de despliegue con revisión adversarial**: cada despliegue pasa cinco preguntas con evidencia y una segunda pasada que intenta refutarlo. La del 29/11 encontró ocho defectos en el propio plan antes de tocar producción.

- **Primer cliente de pago** en producción desde agosto de 2026.
- **Despliegues verificados por efecto**, no por "el CI está verde": tras el despliegue del 04/11, los 806 PDF de referencia salieron con el mismo SHA-256 que antes, y la verificación pública del cliente real respondió igual.
- **Puerta del signo**: una factura con total negativo en un tipo que no lo admite (F1, F2, F3) ya no se sella ni se remite. La regla se vio fallar en el contenedor antes de arreglarla.
- **Lector de facturas más estricto**: distingue el número de factura de la fecha y extrae el nombre del emisor.
- **Retirar en vez de reparar**: un segundo camino de estampado, sin uso medido y fuera del motor único de colocación, se eliminó con un guard de clase en el CI para que no vuelva.
- **Fallo silencioso cazado**: una tarea programada moría cada noche por el límite duro de Celery porque tres `except Exception` se tragaban el aviso del límite blando. Ahora todo `except` dentro de una tarea relanza ese aviso, y el criterio de aceptación es el informe del guardián, no la fecha de un fichero.
- **Seguridad de dependencias**: las alertas se priorizan por exposición (las librerías que abren los archivos de los clientes van primero) y se despliegan con verificación y vuelta atrás preparada.

---

## Estado

| Componente | Estado |
|-----------|--------|
| Plataforma | **Producción operativa** (dominio activo, emails funcionando, video demo embebido) |
| Compliance RD 1007/2023 | **Producción real contra AEAT** (`www1.agenciatributaria.gob.es` + cert. FNMT activo) |
| Multi-tenancy | Producción · 0 fugas en suite de invariantes |
| Pagos Stripe | Producción · webhooks idempotentes |
| Observabilidad | Producción · Guardian Hybrid + OTel + Uptime Kuma + Alertmanager |
| Audit trail | Producción · append-only con hashing SHA-256 |
| Panel especializado para gestorías | En curso |
| API pública documentada | Roadmap |

---

## Roadmap

**Completado**
- [x] Pipeline OCR multi-backend con confianza por documento.
- [x] Doble QR (tributario AEAT + pago Stripe).
- [x] Multi-tenancy con tests de invariantes.
- [x] Audit trail append-only + hash chain SHA-256.
- [x] Cifrado de campos sensibles AES-256 Fernet (migrado de PyCrypto a `cryptography`).
- [x] Stripe end-to-end con webhooks idempotentes.
- [x] Observabilidad OTel completa + Guardian Hybrid custom + Uptime Kuma.
- [x] **Integración AEAT VERI\*FACTU en producción** (certificado FNMT activo, namespace 4-params strict).
- [x] HttpOnly cookies + refresh token rotation + 2FA.
- [x] DAST mandatory staging + SAST en CI + supply-chain policy.

**En curso**
- [ ] Panel especializado para gestorías multi-cliente (entitlements + tenant switcher).
- [ ] API pública documentada para integradores.
- [ ] Webhooks de salida configurables (proveedor → tenant).

**Roadmap**
- [ ] App móvil iOS / Android.
- [ ] Marketplace de plantillas y conectores ERP.
- [ ] Migración a cloud provider con auto-scaling horizontal.

---

## Compliance

| Norma | Estado |
|-------|--------|
| RD 1007/2023 (VERI\*FACTU) | **Producción real contra AEAT** · cert. FNMT activo · QR fiscal 4-params strict (ADR-0051/0053/0061) |
| RGPD / LOPDGDD | PII redaction · derecho al borrado · breach notification procedure · cifrado AES-256 Fernet (ADR-0001/0036) |
| LSSI | Cookie consent + política privacidad |
| Inmutabilidad fiscal | FSM enforced · tests automáticos sobre status `emitted` (ADR-0003) |
| Audit trail | Append-only + SHA-256 (ADR-0057) |
| Auth & sesiones | Argon2id + HttpOnly cookies + refresh token rotation + 2FA (ADR-0008/0031/0034/0035) |
| Supply chain | Dependabot activo · SAST (Semgrep + Bandit + detect-secrets) · DAST mandatory staging (ADR-0066/0067/0068) |

---

## Documentación

- [docs/overview.md](docs/overview.md) — visión completa, lectura de 5 minutos.
- [docs/architecture.md](docs/architecture.md) — arquitectura técnica detallada.
- [docs/workflows.md](docs/workflows.md) — flujos principales del producto.
- [docs/metrics.md](docs/metrics.md) — métricas y resultados verificables.

---

## Caso de uso típico — gestoría

Una gestoría con 60 clientes pymes necesita que **todos** estén adaptados a VERI\*FACTU antes del 6 de octubre de 2028.

Flujo con SelloQR:

1. La gestoría crea una cuenta multi-tenant.
2. Cada cliente queda aislado en su propio tenant.
3. La gestoría sube los PDFs de facturas de cada cliente (manual o vía batch).
4. SelloQR sella cada factura con doble QR fiscal + pago.
5. Las facturas selladas quedan inmutables y disponibles para la AEAT.
6. La gestoría descarga reportes por cliente para auditoría.

Resultado: adaptación masiva sin cambio de ERP del cliente final.

---

## Sistema operativo de ingeniería aplicado

Este proyecto sigue un sistema operativo de ingeniería propio del autor, replicado y mejorado cross-proyecto a lo largo de múltiples proyectos del ecosistema. La documentación es activo de primera clase, no afterthought.

**5 protocolos doctrinales activos**:

- **Automation Engineering Protocol** — stage-gate horizontal de cambio: change-spec → guard layer → release train → rollback playbook. Cada cambio significativo pasa por este flujo antes de tocar producción.
- **Prompt Engineering Protocol** — diseño modular de prompts con estructura fija (required / optional / exclusion keywords + patterns regex + confidence scoring + anti-echo + whitelist validator + schema JSON validation). Cada prompt es unidad testeable independiente.
- **Post-Development Verification Protocol** — 4 niveles de verificación tras cada cambio: estática (lint, type, SAST) + integración (suite) + canarios E2E con datos sintéticos + observabilidad diaria (golden signals + error budget).
- **Post-Development Gates** — 94 gates pre-merge / pre-deploy / post-deploy con checklist bloqueante. Sin gate verde → no avanza.
- **Frozen Zones & Regression Prevention** — distinción explícita CONFIG (estable) vs HEALTH (móvil), auditoría holística periódica, mapa de zonas frozen para prevenir regresión cross-pieza.

**Disciplina cross-proyecto**:

- Cada decisión estructural se documenta como ADR versionada con contexto + alternativas evaluadas + consecuencias + plan de rollout.
- Cada cambio significativo pasa por `verify-findings` adversarial (auditoría con segundo agente independiente, ratio de ruido objetivo < 15%).
- Documentación arc42 + C4 (Context + Container) + runbooks operativos + postmortems formales. Detalle completo del protocolo en [`docs/documentation-protocol.md`](docs/documentation-protocol.md).
- Engineering-playbook propio con **45+ archivos doctrinales vivos cross-proyecto**, evolucionado iterativamente desde incidentes reales.

*Detalles operativos completos del playbook bajo acuerdo de confidencialidad.*

---

## Contacto

**SatData Solutions**
Valencia, España

- Email: solutions.satdata@gmail.com
- LinkedIn: [Kamil Slodki](https://www.linkedin.com/in/kamil-adrian-slodki/)
- Portfolio: [satdata-portfolio](https://github.com/KamilSlodki/satdata-portfolio)

> **Solicita una demo guiada o caso de éxito completo bajo NDA.**

---

## Nota sobre este repositorio

Este repositorio es la **vitrina técnica pública** de SelloQR. No contiene el código fuente del producto, que se mantiene en repositorio privado. Su propósito es mostrar la arquitectura, decisiones de diseño y madurez técnica para clientes potenciales, partners e interesados en evaluar capacidad técnica.

Para acceso al producto, demos, o conversaciones técnicas detalladas, contactar por los canales arriba.
