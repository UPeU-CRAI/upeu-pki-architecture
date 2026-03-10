# Arquitectura PKI Objetivo (Mothership-Satellite)

## 1. Visión general

La arquitectura objetivo adopta un modelo **Mothership-Satellite** donde una sede central (Mothership) concentra los servicios críticos de confianza y gobierno criptográfico, mientras que sedes satélite consumen capacidades de emisión, validación y autenticación de manera segmentada.

### Objetivos de diseño

- Mantener la **raíz de confianza** fuera de línea.
- Minimizar superficie de exposición de las CA emisoras.
- Soportar autenticación de red con **EAP-TLS** y certificados de dispositivo/usuario.
- Integrar gestión de ciclo de vida de certificados con **Intune** y control de identidad con **Entra ID**.
- Permitir expansión a nuevos satélites sin rediseño de la jerarquía.

## 2. Componentes principales

1. **Offline Root CA**
   - Firma exclusivamente certificados de CA subordinada y listas de revocación de su ámbito.
   - Se opera en ventanas controladas y con custodia reforzada.

2. **Issuing CA (EJBCA Community)**
   - Emite certificados de usuario, dispositivo y servicio.
   - Publica CRL y atiende OCSP según perfiles de validación.

3. **RA/SCEP**
   - Punto de enrolamiento para dispositivos gestionados.
   - Intermedia solicitudes entre plataformas de gestión y la Issuing CA.

4. **Servicios de validación (OCSP/CRL Distribution)**
   - Responden al estado de certificados para clientes, RADIUS y servicios internos.

5. **Plano de acceso de red (FreeRADIUS + EAP-TLS)**
   - Realiza validación de cadena, estado de revocación y políticas de autorización.

6. **Plano de identidad y dispositivos (Intune + Entra ID)**
   - Orquesta perfiles, cumplimiento y distribución de certificados.

## 3. Principios de segmentación

- Separación por zonas: administración PKI, emisión, validación y consumo.
- Tráfico administrativo restringido por listas de control y salto bastión.
- Sin exposición directa de la CA emisora a internet pública.
- Publicación controlada de endpoints OCSP/CRL en zona intermedia.

## 4. Modelo operativo

- Gobierno central define políticas de perfiles y validez.
- Satélites aplican políticas locales de acceso (SSID/VLAN/roles).
- Cambios de política criptográfica se gestionan por CAB técnico.
- Evidencias de emisión, revocación y renovación se preservan para auditoría.

## 5. Riesgos principales y mitigaciones

- **Compromiso de CA emisora**: segmentación fuerte, HSM recomendado y rotación planificada.
- **No disponibilidad de OCSP/CRL**: alta disponibilidad y ventanas de gracia controladas.
- **Errores de enrolamiento masivo**: validaciones previas en entorno piloto.
- **Desalineación identidad-certificado**: mapeo estricto entre atributos de Entra ID y plantillas de certificado.

## 6. Referencias

- `docs/pki-hierarchy/jerarquia-pki.md`
- `docs/integrations/freeradius-eap-tls.md`
- `docs/integrations/intune-entra-compatibilidad.md`
- `docs/security/modelo-seguridad-pki.md`
