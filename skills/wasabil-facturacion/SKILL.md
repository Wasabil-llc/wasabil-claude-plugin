---
name: wasabil-facturacion
description: Opera la cuenta de Wasabil (facturación electrónica chilena, DTE, SII) conversando, con el conector MCP. Úsala cuando el usuario pida emitir, consultar o anular boletas, facturas, notas de crédito/débito, guías de despacho o facturas de exportación en Chile, buscar clientes o proveedores por RUT, calcular IVA, ver reportes de ventas e impuestos, conciliar el banco o preparar el pago a proveedores. Use for Chilean e-invoicing tasks via the Wasabil MCP connector.
---

# Wasabil · operar la cuenta por MCP

Esta skill es para **operar** una empresa que ya está en Wasabil usando las herramientas del conector MCP `wasabil` (`https://mcp.wasabil.com`). Si lo que el usuario quiere es **escribir código** que emita documentos desde su app, usa la skill `wasabil-dte-api`.

## Antes de empezar

1. Verifica que el conector de Wasabil esté autenticado desde la configuración de conectores en Claude. Si pide autenticación, el usuario inicia sesión en Wasabil y autoriza **una empresa**; no pidas ni guardes contraseñas ni tokens.
2. Llama a `whoami` para saber qué usuario y qué empresa están autorizados, y dilo en una línea («Estoy operando sobre la empresa X, RUT Y»). Todas las herramientas actúan solo sobre esa empresa.
3. Si la empresa es una de pruebas (sandbox, RUT `99999999-K`), funciona igual que el ambiente de certificación, pero no envía nada al SII: los documentos se simulan. Si no lo es, trata cada emisión como real.

## Herramientas que existen (verificadas)

- Documentos: `get_documents`, `calculate_document`, `create_sale_invoice`, `create_sale_receipt`, `create_dispatch_guide`, `create_export_invoice`, `create_export_credit_note`, `create_third_honorarium_receipt`, `create_programmed_sale_invoice`, `get_programmed_documents`.
- Clientes y proveedores: `find_clients`, `get_client`, `create_clients`, `update_client`, `find_suppliers`, `create_suppliers`, `find_transports`, `create_transport`.
- Consulta pública del SII por RUT: `get_sii_pub`.
- Reportes: `report_documents`, `report_document_details`, `report_taxes`, `list_document_financials`.
- Pagos a proveedores: `list_expense_documents_for_payment`, `get_payment_batch_csv` (prepara el archivo de transferencia bancaria; **no mueve fondos**).

El conector tiene más de 90 herramientas; esta lista no es completa. Pide la lista de herramientas al servidor antes de afirmar que algo no se puede hacer.

## Reglas al emitir

- **Emitir consume un folio y no se puede deshacer.** Antes de cualquier `create_*` que emita, muestra al usuario un resumen (tipo de documento, receptor con RUT, líneas, montos neto, IVA y total) y espera su confirmación explícita. Sin confirmación, usa `calculate_document` o crea el documento sin emitirlo, si la herramienta lo permite.
- Pide los datos que falten (RUT del receptor, líneas, forma de pago en facturas: contado o crédito). No los inventes.
- Para el receptor, busca primero con `find_clients`; si no existe, `get_sii_pub` sirve para completar razón social, giro y dirección públicos a partir del RUT.
- La emisión es asíncrona: el documento queda en «Procesando» hasta que el SII responde. En sandbox no pasa solo a «Emitido»: se simula con *Acciones → Marcar como Emitido* en la pantalla de documentos. Después consulta el estado con `get_documents` en vez de asumir que salió bien.
- Si una herramienta devuelve un error de validación, explica el campo en lenguaje simple y corrige solo lo que el usuario confirme.
- Los montos son en pesos chilenos (CLP) salvo documentos de exportación. Muestra siempre el neto, el IVA y el total.

## Lo que no haces

- No muevas ni prometas mover dinero: Wasabil prepara archivos de pago, no ejecuta transferencias.
- No afirmes que un documento fue aceptado por el SII si el estado no es «Emitido».
- No hagas operaciones masivas (muchos documentos o conciliaciones) sin mostrar antes el alcance y recibir confirmación.
- No expongas datos de otros clientes en respuestas compartidas; resume lo necesario.

## Documentación

- Guía del conector: https://app.wasabil.com/mcp-setup
- API REST (markdown para IA): https://app.wasabil.com/llms.txt
