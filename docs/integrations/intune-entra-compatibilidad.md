# Compatibilidad Esperada con Intune y Entra ID

## 1. Objetivo

Establecer criterios de compatibilidad funcional entre la PKI corporativa, Intune y Entra ID para provisión y uso de certificados en escenarios de acceso seguro.

## 2. Capacidades esperadas

- Emisión de certificados para dispositivos gestionados por Intune.
- Asociación de identidad de usuario/dispositivo con atributos de Entra ID.
- Renovación controlada de certificados antes de vencimiento.
- Revocación efectiva para dispositivos no conformes o retirados.

## 3. Consideraciones de diseño

- Plantillas de certificado alineadas a casos de uso (usuario vs dispositivo).
- Mapeo estable entre identificadores de directorio y subject/SAN.
- Políticas de cumplimiento que condicionen acceso de red o aplicaciones.
- Gestión de ciclo de vida integrada con estado de administración del dispositivo.

## 4. Compatibilidad criptográfica esperada

- Tamaño y algoritmo de clave soportados por clientes administrados.
- EKU adecuado para autenticación cliente cuando se use EAP-TLS.
- Cadenas de confianza instaladas en perfiles de configuración.

## 5. Limitaciones conocidas a validar en piloto

- Diferencias de comportamiento entre plataformas (Windows, macOS, móviles).
- Latencia entre revocación en PKI y aplicación efectiva en controles de acceso.
- Dependencias de conectividad para enrolamiento y renovación.

## 6. Criterios mínimos de aceptación

1. Enrolamiento exitoso en población piloto representativa.
2. Autenticación EAP-TLS funcional con certificados emitidos por la PKI.
3. Revocación comprobable y observable en logs de validación.
4. Renovación sin intervención manual en condiciones normales.
