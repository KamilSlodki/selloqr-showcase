# SelloQR — visión completa

**Lectura: 5 minutos.**

## Qué es SelloQR

SelloQR es una plataforma SaaS que permite a empresas, autónomos y gestorías en España adaptarse a la normativa **VERI\*FACTU (RD 1007/2023)** sin reemplazar su software de facturación existente.

El usuario sube facturas PDF, SelloQR las sella con un **doble QR** (uno tributario verificable por la AEAT, otro de pago instantáneo vía Stripe), y devuelve la factura adaptada e inmutable.

## Por qué existe

VERI\*FACTU obliga, con plazo vigente del 6 de octubre de 2028 tras el aplazamiento de noviembre de 2026, a emitir facturas con un sello fiscal verificable. La mayoría de pymes y autónomos:

- Usan software de facturación legacy o sistemas mixtos (Excel, ERPs antiguos, plantillas Word).
- No pueden permitirse migrar a un sistema certificado completo (coste y disrupción).
- Necesitan una capa de adaptación, no un reemplazo.

SelloQR es esa capa: **adapta lo que ya tienen sin obligar a cambiarlo**.

## Cómo funciona

1. **Upload**: el usuario sube la factura PDF.
2. **Validación**: SelloQR verifica estructura, integridad y campos requeridos.
3. **Sellado**: se genera el doble QR (tributario + pago) y se embebe en el PDF.
4. **Inmutabilidad**: la factura sellada se marca como `emitted`. A partir de ese momento, no puede modificarse.
5. **Audit trail**: se registra el evento con hash SHA256 en cadena verificable.
6. **Descarga**: el usuario obtiene la factura sellada lista para AEAT y para cobro.

## A quién va dirigido

- **Pymes** con facturación recurrente que no quieren cambiar su flujo.
- **Autónomos** que facturan a empresas y necesitan VERI\*FACTU sin coste alto.
- **Gestorías** que gestionan facturación de N clientes y necesitan adaptación masiva.

## Qué lo diferencia

- **Doble QR**: no solo cumple normativa, también acelera el cobro (QR de pago Stripe embebido).
- **Multi-tenancy nativa**: una cuenta gestoría puede aislar N clientes con tests de invariantes que prueban la separación.
- **Inmutabilidad estructural**: no es una promesa, es una invariante con tests automatizados que la verifican.
- **Audit trail verificable**: hash chain auditable end-to-end.
- **Madurez técnica**: 82 ADRs versionadas, 4 000+ tests passing (3 100 backend + 1 016 frontend), observabilidad OTel + Guardian Hybrid custom, SLI/SLOs definidos por flujo crítico.

## Estado del producto

- **Producción operativa** con doble QR (AEAT + pago Stripe).
- **Compliance RD 1007/2023 en producción real contra AEAT** (certificado FNMT activo, namespace 4-params strict).
- Pagos Stripe end-to-end con webhooks idempotentes.
- Multi-tenancy con 0 fugas en suite de invariantes.
- Observabilidad OTel completa + Guardian Hybrid custom (16+ health checks + bundle de incidentes asistido por IA).
- HttpOnly cookies + refresh token rotation + 2FA + DAST mandatory staging.

Pendiente roadmap: panel especializado para gestorías multi-cliente, API pública documentada, webhooks salientes configurables.

## Equipo y respaldo

SelloQR es desarrollado por **SatData Solutions**, marca profesional de un consultor/desarrollador B2B con +25 proyectos en activo en stack FastAPI, automatización, compliance fiscal y OCR. El producto sigue un sistema operativo de ingeniería propio con auditorías cross-proyecto, gates de seguridad pre-merge/deploy y trazabilidad por ADR.

Más detalles: [solutions.satdata@gmail.com](mailto:solutions.satdata@gmail.com).
