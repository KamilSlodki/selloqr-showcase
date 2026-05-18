# Diagramas — guía

El README principal y `docs/architecture.md` ya incluyen **diagramas Mermaid** embebidos que renderizan directamente en GitHub. No es estrictamente necesario añadir diagramas SVG, pero mejora la calidad visual.

## Diagramas opcionales recomendados

### `c4-context.svg`

Diagrama C4 Nivel 1 (Contexto) en SVG limpio.

**Herramientas sugeridas:**
- [Excalidraw](https://excalidraw.com/) — sketchy, profesional.
- [draw.io](https://app.diagrams.net/) — formal, exportable a SVG.
- [Structurizr](https://structurizr.com/) — específico C4, generación automática.

### `c4-container.svg`

Diagrama C4 Nivel 2 (Contenedores) mostrando frontend / backend / data layer / external.

### `c4-component.svg` — opcional

Diagrama C4 Nivel 3 (Componentes) del backend mostrando los servicios internos (auth, invoice FSM, QR generation, audit log, etc.).

## Convenciones

- Formato: SVG (vectorial, escalable, accesible).
- Colores: paleta consistente con la marca SatData Solutions.
- Tipografía: sans-serif limpia (Inter, IBM Plex, sistema).
- Sin elementos identificables del entorno real (paths, hostnames, IPs, tokens, nombres de cliente).
- Versionado: si actualizas un diagrama, mantén el nombre del archivo (sustituye, no añadas `-v2`).

## Después de añadir diagramas

Actualiza `docs/architecture.md` para referenciar los SVG:

```markdown
## Vista de contexto

![C4 Context](../assets/diagrams/c4-context.svg)
```

Y elimina los diagramas Mermaid si los SVG los sustituyen (o mantén ambos, los Mermaid son fallback si los SVG no cargan).
