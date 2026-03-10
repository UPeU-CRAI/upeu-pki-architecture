# UPeU PKI Architecture

Repositorio documental para el diseño de una **PKI empresarial** basada en **EJBCA Community** con integración a **FreeRADIUS**, autenticación **EAP-TLS** y compatibilidad con **Intune / Entra ID** bajo un patrón de arquitectura **Mothership-Satellite**.

## Propósito

Definir una línea base técnica, operativa y de seguridad para construir y operar una PKI corporativa robusta, auditable y escalable para múltiples sedes o dominios administrativos.

## Alcance

Este repositorio incluye exclusivamente:

- Arquitectura objetivo y decisiones de diseño.
- Jerarquía de certificación y perfiles de emisión.
- Integraciones de identidad, MDM y control de acceso de red.
- Lineamientos de seguridad, operación y continuidad.
- ADR (Architecture Decision Records).
- Runbooks operativos base.
- Diagramas Mermaid para comunicación técnica.

No incluye artefactos de despliegue (infraestructura como código, scripts, contenedores o configuraciones ejecutables).

## Relación con otros repositorios

Este repositorio debe convivir con:

1. **Repositorio de despliegue PKI**
   - Contiene automatización, configuración de plataformas y pipelines.
   - Consume las decisiones y estándares definidos aquí.

2. **Repositorio de operación y observabilidad**
   - Contiene dashboards, alertas y playbooks de monitoreo.
   - Debe alinearse con los runbooks de este repositorio.

3. **Repositorio de políticas de seguridad y cumplimiento**
   - Define políticas corporativas y controles regulatorios.
   - Referencia la arquitectura y controles técnicos documentados aquí.

## Estructura

- `docs/architecture/`: arquitectura objetivo de la PKI.
- `docs/pki-hierarchy/`: jerarquía de CA, OCSP/CRL y RA/SCEP.
- `docs/security/`: controles técnicos y principios de seguridad.
- `docs/integrations/`: integración con FreeRADIUS, EAP-TLS e Intune/Entra.
- `docs/operations/`: operación diaria, capacidades y responsabilidades.
- `adr/`: decisiones de arquitectura.
- `runbooks/`: procedimientos operativos críticos.
- `diagrams/`: diagramas Mermaid reutilizables.

## Estado esperado para equipo de infraestructura

Al adoptar este repositorio, el equipo cuenta con:

- Arquitectura de referencia aprobable en comité técnico.
- Decisiones de arquitectura trazables (ADR).
- Procedimientos base para incidentes y mantenimiento.
- Base documental para iniciar implementación controlada.
