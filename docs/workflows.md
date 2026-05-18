# Flujos principales de SelloQR

## 1. Sellado de factura individual

```mermaid
sequenceDiagram
    actor User as Usuario
    participant FE as Frontend
    participant API as FastAPI
    participant DB as PostgreSQL
    participant S3 as MinIO
    participant Stripe

    User->>FE: Sube factura PDF
    FE->>API: POST /invoices (multipart)
    API->>API: Validación estructura PDF
    API->>API: Extracción datos fiscales
    API->>API: Generación QR tributario (HMAC-SHA256)
    API->>Stripe: Creación PaymentLink (cobro)
    Stripe-->>API: payment_link_url
    API->>API: Generación QR pago
    API->>API: Sellado PDF con doble QR
    API->>S3: Almacena PDF sellado
    API->>DB: Crea registro invoice (status=emitted)
    API->>DB: Audit event (hash chain)
    API-->>FE: invoice_id + download_url
    FE-->>User: Factura sellada lista
```

**Invariantes verificadas en este flujo:**
- La factura, una vez en estado `emitted`, no puede modificarse.
- El audit event referencia hash del anterior (cadena íntegra).
- El `tenant_id` se enforced en todas las queries (multi-tenancy).

## 2. Multi-tenancy: gestoría con varios clientes

```mermaid
flowchart TD
    Gestor[Gestoría]
    Gestor -->|Login| Account[Cuenta gestoría]
    Account --> Tenant1[Tenant: Cliente A]
    Account --> Tenant2[Tenant: Cliente B]
    Account --> TenantN[Tenant: Cliente N]
    Tenant1 --> InvA[Facturas cliente A]
    Tenant2 --> InvB[Facturas cliente B]
    TenantN --> InvN[Facturas cliente N]

    style Tenant1 fill:#e1f5ff
    style Tenant2 fill:#fff4e1
    style TenantN fill:#f0e1ff
```

Cada tenant tiene:
- Aislamiento estricto de datos (cero fuga entre tenants verificada por tests).
- Permisos diferenciados por usuario de la gestoría.
- Facturación y métricas separadas.
- Audit trail propio.

## 3. Cobro instantáneo vía QR de pago

```mermaid
sequenceDiagram
    actor Cliente as Cliente final
    actor Emisor as Pyme emisora
    participant Factura as Factura sellada
    participant Stripe
    participant API as SelloQR API

    Emisor->>Cliente: Envía factura sellada (PDF con doble QR)
    Cliente->>Factura: Escanea QR de pago
    Factura-->>Cliente: Redirige a Stripe Checkout
    Cliente->>Stripe: Realiza pago
    Stripe->>API: Webhook payment.succeeded
    API->>API: Verifica firma webhook (idempotencia)
    API->>API: Actualiza estado factura
    API->>API: Audit event
    API-->>Emisor: Notificación cobro
```

**Idempotencia**: si Stripe reenvía el webhook (network failure), SelloQR detecta `event_id` duplicado y no duplica la operación.

## 4. Flujo de auditoría AEAT (preparación)

```mermaid
flowchart LR
    AEAT[AEAT solicita auditoría]
    AEAT --> Gestoria[Gestoría / Empresa]
    Gestoria --> Export[Export desde SelloQR]
    Export --> AuditPack[Audit pack:<br/>- Facturas selladas<br/>- Hash chain<br/>- Audit events<br/>- Tenant evidence]
    AuditPack --> AEAT
```

El audit pack incluye:
- Cadena hash verificable de extremo a extremo.
- Cada factura con su QR tributario y firma HMAC.
- Eventos timestamped con hash referenciando al anterior.
- Evidencia de inmutabilidad (intentos de modificación rechazados están loggeados).

## 5. Onboarding rápido (5 minutos)

```mermaid
flowchart LR
    Start([Cliente nuevo]) --> Signup[Crea cuenta]
    Signup --> Tenant[Configura tenant<br/>NIF, razón social]
    Tenant --> Stripe[Conecta Stripe<br/>opcional]
    Stripe --> First[Sube primera factura]
    First --> QR[Recibe doble QR]
    QR --> Done([Listo para producción])
```

Sin instalaciones. Sin integraciones complejas. Sin migración del ERP existente.
