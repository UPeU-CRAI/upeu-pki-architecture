# ADR-002: Usar Root CA fuera de línea

- Estado: Aprobado
- Fecha: 2026-03-10

## Contexto

La clave raíz representa el máximo nivel de confianza y su exposición comprometería toda la jerarquía PKI.

## Decisión

Operar la Root CA en modalidad offline, activándola únicamente durante ceremonias controladas para firma de subordinadas y operaciones estrictamente necesarias.

## Consecuencias

- Disminuye superficie de ataque sobre el ancla de confianza.
- Incrementa rigor procedimental y tiempos de operación de ceremonias.
- Requiere planificación anticipada de vigencias y renovación de subordinadas.
