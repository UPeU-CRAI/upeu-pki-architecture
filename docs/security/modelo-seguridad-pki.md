# Modelo de Seguridad PKI

## Principios

- **Defensa en profundidad** para componentes de confianza.
- **Mínimo privilegio** para operadores, servicios y cuentas técnicas.
- **No repudio y trazabilidad** de toda operación sensible.
- **Segregación de funciones** entre administración, auditoría y operación.

## Controles técnicos mínimos

1. Segmentación de red para Root CA, Issuing CA, RA/SCEP y validadores.
2. Políticas de hardening para hosts PKI.
3. Gestión de secretos y claves con controles de custodia.
4. Registro centralizado de eventos de emisión, revocación y administración.
5. Revisión periódica de perfiles de certificados y vigencias.

## Controles organizacionales

- Comité de gobierno criptográfico.
- Procedimientos formales de cambio y excepción.
- Entrenamiento operativo para equipo de infraestructura.
