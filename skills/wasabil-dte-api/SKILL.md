---
name: wasabil-dte-api
description: Escribe y prueba código que emite documentos tributarios electrónicos chilenos (boleta 39, factura 33, notas de crédito/débito, guías de despacho, exportación) con la API REST de Wasabil. Úsala cuando el usuario construya una app, SaaS o tienda online con IA y necesite facturación o boletas con el SII de Chile, endpoints de emisión, webhooks de estado, sandbox o idempotencia. Use for building Chilean DTE/SII invoicing into an application via the Wasabil API.
---

# Wasabil · emitir DTE desde el código de tu app

Usa esta skill para **escribir el código** de la integración. Para operar la cuenta conversando, usa `wasabil-facturacion`.

## Fuente de verdad: lee la documentación antes de escribir código

La doc está en markdown plano y se regenera con cada deploy. No dependas de lo que recuerdes de los campos: léela.

1. Índice: https://app.wasabil.com/llms.txt
2. Flujo de creación, idempotencia y emisión: https://app.wasabil.com/llms/documents-create.txt
3. Body completo por tipo de DTE (uno por archivo), por ejemplo:
   - Boleta (39): https://app.wasabil.com/llms/dte/39-boleta-de-venta.txt
   - Factura (33): https://app.wasabil.com/llms/dte/33-factura-de-venta.txt
   - Nota de crédito (61), guía de despacho (52), exportación (110): tabla en el archivo del punto 2.
4. Webhooks: https://app.wasabil.com/llms/webhooks.txt

Cada archivo es autocontenido (URL base, auth, ejemplos de request y response). Con el de la tarea alcanza.

## Lo mínimo (verificado en la documentación)

- URL base: `https://api.wasabil.com/api`
- Auth: `Authorization: Bearer {token}`. Un token pertenece a **una sola empresa** y se crea en https://app.wasabil.com/api-tokens
- `Content-Type: application/json` en POST y PUT.
- Todas las respuestas tienen la forma `{ success, status, error, errorCode, validation, data }`. Los errores por campo vienen en `validation`.
- Prueba el token con `GET /api/whoami`.

## Sandbox primero

No hay una URL distinta: el sandbox se distingue por el RUT de la empresa. El usuario crea en https://app.wasabil.com una empresa con RUT `99999999-K`, saca un token de esa empresa y lo usa. El sandbox funciona igual que el ambiente de certificación, pero no envía nada al SII; los documentos se simulan (folio, XML y PDF de prueba) y no se envían correos. La empresa sandbox se borra sola a los 20 días de creada: cuando pase, se crea otra con el mismo RUT y se genera un token nuevo.

En sandbox ningún documento pasa solo a «Emitido»: al enviarlo a emitir queda en «Procesando» hasta que alguien simula la respuesta. Desde la pantalla de documentos, *Acciones → Marcar como Emitido* simula que el SII lo aceptó y *Acciones → Marcar como Fallido* simula que lo rechazó. Por API: `POST /api/sandbox-documents/{document|uuid}/set-issued` y `POST /api/sandbox-documents/{document|uuid}/set-failed` (en masa: `POST /api/documents/bulk/sandbox-issued` y `bulk/sandbox-failed`). Las respuestas traen `"sandbox": true`.

## Emitir un documento

`POST /api/documents`. Campos clave: `sii_document_type_id` (39, 33, 61…), `details` (`name`, `price`, `quantity`), `issue: true` para crear y emitir en un paso, `idempotency_key`, `notification_url` para recibir por webhook el aviso cuando el documento queda emitido, y `notify_all: true` (en el body, junto a `notification_url`) si también quieres recibir los demás cambios de estado.

```bash
curl -X POST https://api.wasabil.com/api/documents \
  -H "Authorization: Bearer $WASABIL_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "sii_document_type_id": 39,
    "issue": true,
    "idempotency_key": "orden-1001",
    "details": [{ "name": "Plan mensual", "price": 11900, "quantity": 1 }]
  }'
```

- En la boleta (39) el `price` ya incluye IVA por defecto, y no se envía `document_date` (siempre es hoy). El receptor es opcional: sin `client_id` ni `receiver_rut`, se emite sin receptor.
- La factura (33) exige `payment_method` (`contado` o `credito`) y datos del receptor; revisa el archivo del tipo.
- Los montos se pueden calcular sin crear el documento: https://app.wasabil.com/llms/documents-amounts.txt

## Reglas que no se negocian

1. **Siempre `idempotency_key`** en las creaciones. Emitir consume un folio y no se puede deshacer; un reintento sin clave puede terminar en dos DTE. Una clave = un documento, para siempre (usa un id estable de tu sistema, como el de la orden).
2. **La emisión es asíncrona.** El documento queda en «Procesando» hasta que responde el SII; en sandbox ningún documento pasa solo a «Emitido»: hay que marcarlo como Emitido o Fallido (ver «Sandbox primero»). Estados: 6 Pendiente · 2 Procesando · 3 Emitido · 4 Fallido. Entérate por webhook (`notification_url`) o con `GET /api/documents/{uuid}/status`. El webhook avisa solo cuando el documento queda emitido (3 Emitido); para recibir también los demás cambios de estado (6 Pendiente, 2 Procesando, 4 Fallido) manda además `"notify_all": true` al crear el documento, o en el webhook global: sin eso, un documento fallido no te llega. No marques una venta como facturada hasta ver «Emitido».
3. **El token va en una variable de entorno** (`WASABIL_TOKEN`), nunca en el código, en el repo ni en el frontend. La llamada a la API se hace desde el servidor.
4. **Antes de ejecutar contra una empresa que no sea sandbox, pide confirmación al usuario.** Por defecto desarrolla y prueba solo contra `99999999-K`.
5. **Verifica la firma de los webhooks** si la empresa tiene secreto generado (ver la doc de webhooks) y responde rápido; Wasabil reintenta.
6. No inventes campos ni códigos: si no está en la doc, no existe. Si hay dudas, lee el archivo del tipo de documento.

## Si tu app atiende a varias empresas

Un token de la API representa una sola empresa. Si tu producto factura en nombre de muchos clientes, la vía es una app del marketplace de Wasabil (cada empresa la instala y consiente, y tú recibes un token por instalación): documentación en https://partners.wasabil.com/llms.txt (léela completa antes de escribir código para ese caso).

## Paso a producción y acuerdos

- Cuando la integración funciona en el sandbox, Wasabil hace la certificación ante el SII de la empresa que va a emitir documentos reales. En algunos casos el SII pide un trámite que solo puede hacer el representante legal de esa empresa, como darle permiso de firma en el sitio del SII.
- Si la app del desarrollador atiende a otras empresas, cada una conecta la suya con el flujo de Wasabil (app de partners, modo `connect`): desde la app del desarrollador se la manda a Wasabil, crea su cuenta y su empresa, elige con qué factura y vuelve a la app. El detalle técnico del modo `connect` está en https://partners.wasabil.com/llms.txt; no inventes pasos que no estén ahí. Si necesita algo más integrado, conversa con el equipo de Wasabil (https://wasabil.com/contacto/).
- Si el usuario busca un acuerdo comercial o de revenue share: «Si quieres un acuerdo comercial o de revenue share, conversa con el equipo de Wasabil» (https://wasabil.com/contacto/ o https://partners.wasabil.com). No menciones porcentajes ni condiciones.

## Probar con el asistente

Una vez conectada la API, pega al asistente: «Vas a generar código contra la API de Wasabil (facturación electrónica chilena). Su documentación en markdown plano está en https://app.wasabil.com/llms.txt».
