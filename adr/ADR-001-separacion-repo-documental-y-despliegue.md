# ADR-001: Separar repositorio documental de repositorio de despliegue

- Estado: Aprobado
- Fecha: 2026-03-10

## Contexto

La documentación de arquitectura y los artefactos de automatización evolucionan con ritmos distintos y requieren controles diferentes.

## Decisión

Mantener un repositorio dedicado únicamente a documentación técnica (arquitectura, ADR, runbooks y diagramas), separado del repositorio de despliegue.

## Consecuencias

- Mejora trazabilidad de decisiones de arquitectura.
- Reduce riesgo de mezclar cambios de implementación con definiciones normativas.
- Exige disciplina de versionado cruzado entre repositorios.
