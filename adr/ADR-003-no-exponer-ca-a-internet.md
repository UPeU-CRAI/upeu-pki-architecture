# ADR-003: No exponer la CA emisora directamente a internet

- Estado: Aprobado
- Fecha: 2026-03-10

## Contexto

La exposición directa de la CA emisora incrementa la probabilidad de ataques remotos contra un componente crítico.

## Decisión

No publicar la Issuing CA en internet pública. Solo se expondrán servicios necesarios de validación o intermediación (por ejemplo OCSP/RA) detrás de controles de seguridad y segmentación.

## Consecuencias

- Reduce riesgo de compromiso de la CA emisora.
- Obliga a diseñar capas intermedias para enrolamiento y validación externa.
- Mejora alineación con prácticas de defensa en profundidad.
