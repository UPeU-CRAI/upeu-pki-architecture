# Runbook: Rotación de CA y Certificados

## Objetivo

Ejecutar rotación planificada de certificados y, cuando aplique, de componentes de CA minimizando impacto operativo.

## Alcance

- Renovación de certificados de servicios PKI.
- Rotación de certificados de Issuing CA por fin de vigencia o política.

## Procedimiento base

1. Inventariar dependencias de confianza y consumidores.
2. Definir ventana de cambio y plan de comunicación.
3. Preparar certificados nuevos y cadena de confianza.
4. Desplegar coexistencia temporal (old/new chain) cuando aplique.
5. Validar autenticación EAP-TLS y flujos críticos.
6. Retirar material anterior según política y confirmar cierre.

## Criterios de éxito

- Sin interrupción no planificada en autenticación.
- Cadena nueva aceptada por validadores y clientes objetivo.
- Evidencias de cambio registradas para auditoría.
