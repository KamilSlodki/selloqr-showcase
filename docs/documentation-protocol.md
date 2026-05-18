# Protocolo de documentación

Este proyecto sigue un protocolo de documentación replicado cross-proyecto en múltiples proyectos del ecosistema del autor. **La documentación es activo de primera clase, no afterthought.**

---

## 5 capas documentales

### 1. arc42 — Marco de arquitectura del software

Marco estandarizado de 12 secciones (introducción + objetivos · restricciones · contexto · estrategia de solución · vista de bloques · vista de runtime · vista de despliegue · conceptos cross-cutting · decisiones arquitectónicas · requisitos de calidad · riesgos · glosario).

**En este repo:**
- [`docs/overview.md`](overview.md) — secciones 1–3 + 8 (concepto cross-cutting) en versión pública.
- [`docs/architecture.md`](architecture.md) — secciones 4–7 (vista de bloques + runtime + despliegue) con diagramas embebidos.
- [`docs/workflows.md`](workflows.md) — vista de runtime detallada (procesamiento QR + verificación).
- [`docs/metrics.md`](metrics.md) — requisitos de calidad medibles.
- Resto (secciones 9–12 con detalle operativo) vive en repositorio privado.

### 2. C4 — Modelo visual de arquitectura

Notación Simon Brown: Context · Container · Component · Code. Diagramas embebidos como **Mermaid** dentro de los `.md` para que GitHub los renderice nativamente sin dependencias externas.

**En este repo:**
- Diagramas C4 Context + Container embebidos en `docs/architecture.md` y `docs/workflows.md`.
- Component + Code permanecen en repo privado por superficie técnica sensible.

### 3. ADR — Architecture Decision Records

Cada decisión estructural se documenta como ADR versionada con plantilla fija:

```
Contexto      → qué problema / qué tensión
Decisión      → qué se eligió
Alternativas  → qué más se evaluó y por qué se descartó
Consecuencias → trade-offs aceptados (positivos y negativos)
Plan rollout  → cómo se materializa
Plan rollback → cómo se revierte si rompe algo
```

El repositorio privado mantiene el conjunto completo. Este showcase referencia el conteo y las decisiones más representativas en el README (ver sección *Decisiones arquitectónicas seleccionadas*).

### 4. Runbooks operativos

Procedimientos paso a paso para incidentes recurrentes, mantenimiento programado, rollback y troubleshooting. Cada runbook tiene cabecera con disparadores, precondiciones, severidad y owner.

### 5. Postmortems formales

Cada incidente productivo cierra con postmortem versionado que incluye cronología, causa raíz (5 whys), acción correctiva (que escala a ADR si aplica) y métrica observable para prevenir recurrencia. Los postmortems alimentan el `engineering-playbook` cross-proyecto cuando el aprendizaje es transferible.

---

## Disciplina cross-proyecto

- **Engineering-playbook propio** con 60+ archivos doctrinales evolucionados iterativamente desde incidentes reales (no copy-paste de buenas prácticas genéricas).
- **`verify-findings` adversarial**: cualquier auditoría / hallazgo pasa por un segundo agente independiente antes de cerrar; ratio de ruido objetivo < 15%.
- **Índice vivo** (`00_INDEX.md`) y **retros formales** (`06_RETROS.md`) por proyecto.
- **Convenciones**: español, sin emojis en archivos de trabajo, tono operativo y directo, "lo que no aporta evidencia, fuera".

---

*Detalles operativos completos del playbook bajo acuerdo de confidencialidad.*
