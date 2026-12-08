# Wasabil para Claude · Wasabil for Claude

**ES** · Facturación electrónica y gestión tributaria chilena (DTE, SII) dentro de Claude. Este plugin conecta Claude con el servidor MCP de Wasabil (`https://mcp.wasabil.com`) y agrega dos skills: una para operar tu cuenta conversando y otra para integrar la API de Wasabil en el código de tu app.

**EN** · Chilean electronic invoicing and tax management (DTE, SII) inside Claude. This plugin connects Claude to Wasabil's MCP server (`https://mcp.wasabil.com`) and adds two skills: one to operate your account by chat, and one to integrate the Wasabil REST API into your app's code.

## Qué incluye / What's included

| Componente | Qué hace |
| --- | --- |
| `.mcp.json` | Registra el conector remoto de Wasabil (más de 90 herramientas, OAuth 2.0 con PKCE; no se comparten credenciales con el agente). |
| skill `wasabil-facturacion` | Guía para emitir y consultar documentos, clientes, proveedores, reportes y conciliación desde el conector. |
| skill `wasabil-dte-api` | Guía para escribir código que emite DTE con la API REST: token, sandbox, idempotencia, estados y webhooks. |

## Instalación / Install

En Claude Code:

```bash
claude plugin marketplace add Wasabil-llc/wasabil-claude-plugin
claude plugin install wasabil-facturacion@wasabil
```

Solo el conector, sin plugin:

```bash
claude mcp add --transport http --scope user wasabil https://mcp.wasabil.com
```

Luego, dentro de una sesión, ejecuta `/mcp`, elige `wasabil` y autentica: se abre el navegador, entras a tu cuenta de Wasabil y autorizas una empresa.

En Claude.ai: Personalizar → Conectores → Agregar conector personalizado → `https://mcp.wasabil.com`.

## Requisitos / Requirements

- Una cuenta de Wasabil (https://wasabil.com).
- Para probar sin emitir documentos reales, crea en Wasabil una empresa sandbox con el RUT `99999999-K`. El sandbox funciona igual que el ambiente de certificación, pero no envía nada al SII; los documentos se simulan (folio, XML y PDF de prueba). La empresa sandbox se borra sola a los 20 días de creada: cuando pase, crea otra con el mismo RUT y genera un token nuevo.
- **EN** · To test without issuing real documents, create a sandbox company with the RUT `99999999-K`. The sandbox works like the certification environment but sends nothing to the SII; documents are simulated (test folio, XML and PDF). The sandbox company is deleted automatically 20 days after it is created: when that happens, create another one with the same RUT and generate a new token.


## Primeros pasos / First steps

Prueba con prompts como:

1. «Muéstrame los últimos documentos emitidos de mi empresa.»
2. «Calcula el IVA y el total de una boleta con dos productos, uno de $11.900 y otro de $5.000, sin emitirla.»
3. «Escribe un endpoint en mi app que emita una boleta electrónica cuando se confirme un pago, usando la API de Wasabil y el sandbox.»

## Seguridad y datos / Security and data

- El conector se autentica por OAuth; el usuario autoriza explícitamente una empresa y cada herramienta opera solo sobre los datos de esa empresa.
- Emitir un documento consume un folio y no se puede deshacer: las skills piden confirmación antes de emitir fuera del sandbox.
- Este plugin no incluye ni solicita API keys; si usas la API, guarda tu token en una variable de entorno, nunca en el código.

## Documentación y soporte / Docs and support

- Desarrolladores: https://wasabil.com/developers/
- Documentación de la API (markdown para IA): https://app.wasabil.com/llms.txt
- Guía del conector MCP: https://app.wasabil.com/mcp-setup
- Apps y marketplace para partners: https://partners.wasabil.com
- Contacto: https://wasabil.com/contacto/

## Producción y partners / Going to production and partners

**ES** · Cuando tu integración funciona en el sandbox, Wasabil hace la certificación ante el SII de la empresa que va a emitir documentos reales. En algunos casos el SII pide un trámite que solo puede hacer el representante legal de esa empresa, como darle permiso de firma en el sitio del SII. Si tu app atiende a otras empresas, cada una conecta la suya con el flujo de Wasabil (app de partners, modo `connect`): desde tu app la mandas a Wasabil, crea su cuenta y su empresa, elige con qué factura y vuelve a tu app. Si necesitas algo más integrado, o quieres un acuerdo comercial o de revenue share, conversa con el equipo de Wasabil en https://wasabil.com/contacto/ o https://partners.wasabil.com.

**EN** · Once your integration works in the sandbox, Wasabil handles the SII certification of the company that will issue real documents. In some cases the SII asks for a step that only that company's legal representative can take, such as granting signing permission on the SII website. If your app serves other companies, each one connects its own through Wasabil's flow (partner app, `connect` mode): your app sends them to Wasabil, they create their account and company, choose how they invoice and come back to your app. If you need something more integrated, or would like a commercial agreement or revenue share, talk to the Wasabil team at https://wasabil.com/contacto/ or https://partners.wasabil.com.

Licencia / License: MIT.
