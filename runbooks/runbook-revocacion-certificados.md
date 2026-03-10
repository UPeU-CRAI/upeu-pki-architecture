# Runbook: Revocación de Certificados

## Objetivo

Revocar certificados comprometidos, no conformes o fuera de política de forma controlada y trazable.

## Disparadores

- Compromiso de clave privada.
- Baja de usuario/dispositivo.
- Incumplimiento de cumplimiento o seguridad.

## Procedimiento base

1. Registrar solicitud y motivo de revocación.
2. Validar autoridad del solicitante y evidencia.
3. Ejecutar revocación en Issuing CA según perfil.
4. Publicar/actualizar CRL y estado OCSP.
5. Verificar propagación en validadores críticos (RADIUS y otros).
6. Documentar cierre y lecciones aprendidas.

## Evidencias mínimas

- ID de certificado revocado.
- Motivo y aprobador.
- Hora de ejecución y hora de propagación efectiva.
