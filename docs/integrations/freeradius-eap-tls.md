# Integración con FreeRADIUS y EAP-TLS

## 1. Objetivo

Definir la integración de la PKI con FreeRADIUS para autenticación 802.1X basada en certificados cliente mediante EAP-TLS.

## 2. Supuestos de arquitectura

- FreeRADIUS consume la cadena de confianza corporativa (Root + Issuing).
- Certificados de usuario/dispositivo son emitidos por EJBCA Community.
- Validación de revocación se realiza por OCSP y/o CRL según política.

## 3. Flujo lógico de autenticación

1. El supplicant inicia autenticación EAP-TLS.
2. FreeRADIUS solicita y valida certificado cliente.
3. FreeRADIUS valida cadena de confianza y estado de revocación.
4. Se aplican políticas de autorización (grupo, rol, cumplimiento).
5. Se entrega acceso de red (aceptación o rechazo).

## 4. Requisitos de interoperabilidad

- Algoritmos criptográficos compatibles entre clientes, RADIUS y CA.
- Presencia de SAN/subject conforme a política de identidad.
- Sincronización horaria confiable para evitar falsos rechazos por vigencia.
- Distribución segura de trust anchors en todos los validadores RADIUS.

## 5. Controles operativos

- Monitorear tasa de rechazos por motivo criptográfico.
- Auditar certificados próximos a expiración en población activa.
- Validar periódicamente continuidad de endpoints OCSP/CRL.

## 6. Riesgos y mitigaciones

- **Revocación no consultada**: forzar validación en política RADIUS.
- **Certificados huérfanos**: inventario y reconciliación con identidad corporativa.
- **Fallas por hora incorrecta**: NTP redundante en infraestructura crítica.
