# Aristóteles · ISTONE (gerente de ventas)

Tablero comercial de ISTONE sobre su Kommo (`sojeda`). Página estática (nginx) + flujo n8n de Digital Crew.

- **Versión:** v4 (9-dic-2026) = formato homologado de Manu (página al commit 019d449) + iteraciones de Mariano (27-nov): llamadas anotadas en notas, conversión dentro del embudo en Resumen, desglose por asesor, seguimiento de 5 toques en 10 días, descalificados por no responder, y el arreglo del descalificado que siguió conversando.
- **Webhook:** `GERENTE-VENTAS-ISTONE-V4` (flujo n8n `x1X3vCxZ7BuFn0tX`). La versión anterior (formato de septiembre) usaba `AI-AUDITORIA-SOJEDA` (flujo `pBaHa4z4mw0pDlJ6`).
- **Dominio:** https://istone-aristoteles.digitalcrew.com.mx (servicio EasyPanel `digital-crew/istone-aca`, sin despliegue automático: dar Deploy después de cada cambio).
- **No se edita este `index.html` a mano.** Se genera con `Sesiones-Claude/istone-v4-build/html_v4_istone.js` (y el flujo con `clonar_v4_istone.js`).
