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

No hay una URL distinta: el sandbox se distingue por el RUT de la empresa. El usuario crea en https://app.wasabil.com una empresa con RUT `99999999-K`, saca un token de esa empresa y lo usa. Un documento emitido en sandbox queda en «Procesando»; para simularlo como «Emitido» (o «Fallido») se usa *Acciones → Marcar como Emitido* en la pantalla de documentos. Simula folio, XML y PDF. En sandbox no se envían correos. Las respuestas traen `"sandbox": true`.

## Emitir un documento

`POST /api/documents`. Campos clave: `sii_document_type_id` (39, 33, 61…), `details` (`name`, `price`, `quantity`), `issue: true` para crear y emitir en un paso, `idempotency_key`, y `notification_url` para recibir el estado final por webhook.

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
2. **La emisión es asíncrona.** El documento queda en «Procesando» hasta que responde el SII. Estados: 6 Pendiente · 2 Procesando · 3 Emitido · 4 Fallido. Entérate por webhook (`notification_url`) o con `GET /api/documents/{uuid}/status`. No marques una venta como facturada hasta ver «Emitido».
3. **El token va en una variable de entorno** (`WASABIL_TOKEN`), nunca en el código, en el repo ni en el frontend. La llamada a la API se hace desde el servidor.
4. **Antes de ejecutar contra una empresa que no sea sandbox, pide confirmación al usuario.** Por defecto desarrolla y prueba solo contra `99999999-K`.
5. **Verifica la firma de los webhooks** si la empresa tiene secreto generado (ver la doc de webhooks) y responde rápido; Wasabil reintenta.
6. No inventes campos ni códigos: si no está en la doc, no existe. Si hay dudas, lee el archivo del tipo de documento.

## Si tu app atiende a varias empresas

Un token de la API representa una sola empresa. Si tu producto factura en nombre de muchos clientes, la vía es una app del marketplace de Wasabil (cada empresa la instala y consiente, y tú recibes un token por instalación): documentación en https://partners.wasabil.com/llms.txt (léela completa antes de escribir código para ese caso).

## Paso a producción y acuerdos

- Wasabil se hace cargo de todo el proceso de certificación para que el desarrollador emita documentos reales. El flujo de onboarding y certificación de Wasabil se puede embeber dentro de la app del desarrollador externo. No hay documentación pública de cómo se embebe ese flujo: si el usuario lo pregunta, dile que el equipo de Wasabil lo acompaña para integrarlo (https://wasabil.com/contacto/) y no inventes pasos.
- Si el usuario busca un acuerdo comercial o de revenue share: «Si quieres un acuerdo comercial o de revenue share, conversa con el equipo de Wasabil» (https://wasabil.com/contacto/ o https://partners.wasabil.com). No menciones porcentajes ni condiciones.

## Probar con el asistente

Una vez conectada la API, pega al asistente: «Vas a generar código contra la API de Wasabil (facturación electrónica chilena). Su documentación en markdown plano está en https://app.wasabil.com/llms.txt».
