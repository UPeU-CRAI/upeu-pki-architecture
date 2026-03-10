# Runbook: Respaldo y Recuperación de PKI

## Objetivo

Garantizar recuperación de capacidades críticas de emisión y validación ante incidentes o pérdida de componentes.

## Alcance

- Respaldos de configuración PKI y metadatos operativos.
- Resguardo de material criptográfico según rol y criticidad.
- Pruebas periódicas de restauración.

## Procedimiento base

1. Ejecutar respaldo según calendario y clasificación de activos.
2. Verificar integridad y cifrado del respaldo.
3. Almacenar copia en ubicación segura y segregada.
4. Realizar prueba de restauración en entorno controlado.
5. Validar operación post-recuperación (emisión, OCSP/CRL, autenticación).
6. Registrar resultados y acciones correctivas.

## Frecuencias sugeridas

- Respaldos operativos: diarios/semanales según criticidad.
- Pruebas de recuperación: trimestrales como mínimo.

## Evidencias mínimas

- Registro de respaldo exitoso.
- Resultado de validación de integridad.
- Acta de prueba de recuperación.
