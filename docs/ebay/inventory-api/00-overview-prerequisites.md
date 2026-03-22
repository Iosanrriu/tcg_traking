# Overview y prerequisitos

## Que modela la Inventory API

La Inventory API gira alrededor de cinco entidades principales:

- `location`: ubicaciones del seller, como tienda, warehouse o fulfillment center.
- `inventory_item`: ficha de inventario por `SKU`.
- `offer`: borrador o listing activo en un marketplace de eBay.
- `inventory_item_group`: agrupacion para listings multi-SKU o multi-variacion.
- `product_compatibility`: compatibilidades por SKU, hoy enfocadas en partes y accesorios automotrices.

## OAuth y scopes

La API usa `OAuth user access tokens`. Para esta API, la referencia oficial de scopes deja dos patrones utiles:

- Lectura: normalmente `https://api.ebay.com/oauth/api_scope/sell.inventory.readonly` o `https://api.ebay.com/oauth/api_scope/sell.inventory`.
- Escritura: `https://api.ebay.com/oauth/api_scope/sell.inventory`.

En la practica, si vamos a crear, actualizar, publicar o retirar ofertas, conviene trabajar con `sell.inventory`.

## APIs relacionadas que casi siempre aparecen

- `Account API v1`: para `optInToProgram` y para crear `payment`, `return` y `fulfillment policies`.
- `Fulfillment API`: para consultar ordenes y manejar tracking una vez que la listing ya vendio.
- `Metadata API`: para capacidades por marketplace/categoria, por ejemplo regulaciones EPR y custom policies.
- `Trading API`: para casos puntuales como `SetUserPreferences` si queremos asegurar `Out-of-Stock Control`, y para consultas heredadas como `GetItem`.

## Prerequisitos operativos antes de publicar

- Tener cuenta del `eBay Developers Program`.
- Tener cuenta seller apta y optada a `business policies`.
- Tener creadas las tres politicas obligatorias:
  - `paymentPolicyId`
  - `returnPolicyId`
  - `fulfillmentPolicyId`
- Tener al menos una `inventory location`.
- Tener un `inventory_item` por cada SKU que se quiera ofrecer.

## Campos minimos que terminan bloqueando la publicacion

La guia oficial de publish requirements aclara que muchos campos no son obligatorios al crear el borrador, pero si al publicar.

### Location

- `merchantLocationKey`
- `location.address`, con una de estas combinaciones:
  - `city` + `stateOrProvince` + `country`
  - `postalCode` + `country`

### Inventory item

- `sku`
- `availability.shipToLocationAvailability.quantity`
- `condition`
- `product.title`
- `product.description`
- `product.aspects`
- `product.imageUrls`

### Inventory item group

- `inventoryItemGroupKey`
- `variantSKUs`
- `aspects`
- `description`
- `imageUrls`
- `title`
- `variesBy.aspectsImageVariesBy`
- `variesBy.specifications[].name`
- `variesBy.specifications[].values`

### Offer

- `offerId` al llamar publish
- `sku`
- `availableQuantity`
- `marketplaceId`
- `format`
- `categoryId`
- `listingPolicies.paymentPolicyId`
- `listingPolicies.returnPolicyId`
- `listingPolicies.fulfillmentPolicyId`
- `merchantLocationKey`
- `pricingSummary.price`
- `listingDuration`

## Restricciones transversales

- Inventory API permite crear objetos incompletos, pero la publicacion valida el conjunto entero.
- `createOrReplaceInventoryItem`, `createOrReplaceInventoryItemGroup` y `updateOffer` reemplazan el objeto actual; no se comportan como `PATCH`.
- Los metodos bulk pueden devolver `207`, asi que el cliente debe procesar resultados por item.
- Cada listing se puede revisar hasta `250` veces por dia calendario.
- Las listings creadas por Inventory API deben mantenerse desde Inventory API.
- Si se usa `bulkMigrateListing`, no toda listing activa es elegible; hay reglas adicionales de migracion en la Selling Integration Guide.

## Real-time Inventory Check

eBay describe `Real-time Inventory Check` como una extension de Inventory API para validar stock al checkout contra un endpoint del merchant.

- El endpoint del merchant debe soportar multiples `SKU` y multiples locations por llamada.
- eBay espera tiempo de respuesta de `500 ms` o menos.
- El endpoint debe exponer autenticacion por usuario y password.
- La habilitacion se solicita mediante `DTS support ticket`.

## Fuentes oficiales

- Overview: `https://developer.ebay.com/api-docs/sell/inventory/overview.html`
- Publish requirements: `https://developer.ebay.com/api-docs/sell/static/inventory/publishing-offers.html`
- OAuth scopes: `https://developer.ebay.com/api-docs/static/oauth-scopes.html`
- Real-time inventory check: `https://developer.ebay.com/api-docs/sell/static/inventory/realtime-inventory-check.html`
