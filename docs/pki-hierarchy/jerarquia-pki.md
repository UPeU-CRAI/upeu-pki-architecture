# Jerarquía PKI Empresarial

## 1. Modelo de confianza

La PKI se compone de una jerarquía de dos niveles:

- **Nivel 0**: Offline Root CA (ancla de confianza).
- **Nivel 1**: Issuing CA (emisión operativa).

Este enfoque reduce el riesgo operativo sobre la raíz y mejora la gobernanza criptográfica.

## 2. Offline Root CA

### Rol

- Firmar certificados de CA subordinadas.
- Firmar CRL de raíz cuando aplique.
- Mantener claves privadas aisladas y custodiadas.

### Controles esperados

- Operación sin conectividad persistente.
- Activación únicamente mediante procedimiento dual-control.
- Custodia de medios y respaldos en bóveda segura.

## 3. Issuing CA (EJBCA Community)

### Rol

- Emitir certificados para:
  - usuarios (EAP-TLS y autenticación corporativa),
  - dispositivos gestionados,
  - servicios internos.

### Perfiles recomendados

- Plantillas diferenciadas por tipo de sujeto y caso de uso.
- Validez moderada para limitar impacto de compromiso.
- Políticas de key usage/extended key usage estrictas.

## 4. OCSP y CRL

### Objetivo

Proveer validación de estado de certificados en línea y por distribución periódica.

### Lineamientos

- Publicar CRL con cadencia coherente al riesgo operativo.
- Configurar OCSP como método primario de validación cuando sea posible.
- Asegurar disponibilidad y monitoreo de endpoints.

## 5. RA / SCEP

### Rol

- Delegar procesos de enrolamiento sin exponer directamente la CA.
- Integrar plataformas de gestión de dispositivos con la emisión.

### Requisitos

- Autenticación fuerte de solicitudes.
- Trazabilidad completa de cada petición de certificado.
- Validaciones de atributos previas a emisión.

## 6. Cadena de confianza esperada

1. Cliente recibe certificado emitido por Issuing CA.
2. Cliente o servicio validador construye cadena hasta Root CA.
3. Servicio de autenticación verifica revocación vía OCSP/CRL.
4. Política de acceso autoriza o rechaza según resultado criptográfico y de identidad.
