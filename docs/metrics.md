# Métricas y resultados verificables

> Esta sección documenta métricas que reflejan el estado real del producto en su entorno operativo. Las cifras concretas con datos de clientes individuales se comparten **bajo NDA**.

## Madurez técnica

| Métrica | Valor |
|---------|-------|
| Decisiones arquitectónicas registradas (ADRs) | **110+ versionadas** |
| Tests backend | **6 000+** entre backend y frontend (recuento estático, diciembre de 2026) |
| Cobertura de invariantes críticos por tests | 100% (multi-tenancy, inmutabilidad, hash chain, HMAC, fiscal chain) |
| Gates pre-merge automatizados | ruff, Bandit, detect-secrets, eslint, prettier, code-health, no-broad-exceptions, no-print |
| Gates CI | Semgrep SAST (p/python + p/owasp-top-ten), pytest backend, npm test frontend, compliance lint |
| Gates pre-prod | **DAST obligatorio en staging** (ADR-0066) |
| Threat model | STRIDE completo y documentado |
| Compliance audit RD 1007/2023 | Producción real contra AEAT, namespace 4-params strict |
| Dependabot | Activo. Las alertas se priorizan por exposición y se despliegan por tandas con verificación y vuelta atrás; no se declara una cifra de alertas abiertas porque cambia cada semana |

## Performance

| Métrica | Objetivo SLO | Estado |
|---------|--------------|--------|
| Latencia endpoints síncronos críticos (P95) | <2s | En SLO |
| Tiempo end-to-end sellado de factura | <30s | En SLO |
| Uptime API (mensual) | 99.5%+ | En SLO |
| Tiempo de procesamiento batch OCR | depende de tamaño documento | medido por documento, no hardcoded |

## Compliance

| Aspecto | Estado |
|---------|--------|
| Cumplimiento estructural RD 1007/2023 | **Producción real contra AEAT** · certificado FNMT activo · namespace VeriFactu strict |
| Inmutabilidad factura emitida | FSM enforced + tests automáticos (ADR-0003) |
| Audit trail append-only | Hash chain SHA-256 íntegro (ADR-0057) |
| GDPR — PII redaction en logs | Implementado y testeado |
| GDPR — derecho al borrado | Implementado |
| Breach notification procedure | Documentado y ejercitado |
| Cookie consent | Implementado y testeado |

## Seguridad

| Control | Implementación |
|---------|----------------|
| Hashing contraseñas | Argon2id + lockout |
| Cifrado at-rest | AES-256 Fernet sobre campos sensibles |
| Cifrado en tránsito | TLS 1.2+ obligatorio |
| Auth | JWT en cookies HttpOnly + rotación de refresh tokens |
| Rate limiting | Redis-backed por IP y por usuario |
| Headers de seguridad | CSP, HSTS, X-Frame-Options, X-Content-Type-Options |
| Secrets management | detect-secrets baseline + gitleaks + rotación documentada |
| SAST | Semgrep + Bandit en cada commit |
| Aislamiento multi-tenant | Enforced + tests de invariantes |

## Observabilidad

| Capa | Tecnología |
|------|------------|
| Traces | OpenTelemetry distribuido |
| Metrics | OpenTelemetry + dashboards golden signals |
| Logs | Estructurados JSON con correlación por trace_id |
| SLI/SLO | Definidos por endpoint crítico con error budget |
| Alerting | Configurado sobre violaciones de SLO |

## Procesamiento OCR

- Pipeline multi-backend con confianza **medida por documento** (no hardcoded).
- Soporte para PDFs multi-página (procesa todas las páginas, no solo la primera).
- Validación robusta: rechaza PDFs corruptos, encriptados, sin estructura válida.

## Roadmap medible

- [x] Doble QR tributario + pago operativo.
- [x] Multi-tenancy con tests de invariantes.
- [x] **Compliance RD 1007/2023 en producción real** contra AEAT (cert. FNMT activo).
- [x] Stripe end-to-end con webhooks idempotentes.
- [x] Cifrado de campos sensibles (migrado PyCrypto → cryptography).
- [x] Observabilidad OTel completa + Guardian Hybrid custom.
- [x] HttpOnly cookies + refresh token rotation + 2FA.
- [x] DAST mandatory staging + SAST en CI + supply-chain policy.
- [ ] Panel especializado para gestorías multi-cliente.
- [ ] API pública documentada para integradores.

## Notas

Las métricas concretas con valores absolutos (facturas procesadas, ingresos, tasas de conversión, clientes activos) se comparten bajo NDA. Esta vitrina enseña la **arquitectura, decisiones y madurez** del producto. Para conversaciones comerciales detalladas: [solutions.satdata@gmail.com](mailto:solutions.satdata@gmail.com).
