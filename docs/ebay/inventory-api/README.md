# eBay Inventory API: mapa local

Este directorio resume la documentacion oficial de la `eBay Sell Inventory API` para usarla como base al generar codigo en este proyecto.

- Fecha de consulta: `2026-03-22`
- Version observada en la documentacion: `Inventory API 1.18.4`
- Contrato base: `OpenAPI 3 JSON`
- Base path productivo: `https://api.ebay.com/sell/inventory/v1`

## Como esta organizada esta carpeta

- [00-overview-prerequisites.md](./00-overview-prerequisites.md): arquitectura general, OAuth, dependencias externas y restricciones globales.
- [01-locations.md](./01-locations.md): manejo de `location`, prerequisito para publicar ofertas.
- [02-inventory-items.md](./02-inventory-items.md): manejo de `inventory_item`, cantidades, producto y bulk updates.
- [03-offers-and-publication.md](./03-offers-and-publication.md): borradores, fees, publicacion, retiro y real-time inventory check.
- [04-variation-groups.md](./04-variation-groups.md): `inventory_item_group` para listings multi-variacion.
- [05-product-compatibility.md](./05-product-compatibility.md): compatibilidad de productos para categorias automotrices.
- [06-listing-migration-and-location-mapping.md](./06-listing-migration-and-location-mapping.md): migracion desde listings existentes y mapeo SKU-location.

## Flujo recomendado de implementacion

1. Obtener `user access token` por OAuth `authorization code grant`.
2. Optar la cuenta de seller a `business policies` y crear politicas en `Account API v1`.
3. Crear al menos una `inventory location`.
4. Crear el `inventory_item` por SKU.
5. Si hay variaciones, crear `inventory_item_group`.
6. Crear `offer` o `bulkCreateOffer`.
7. Opcionalmente consultar `getListingFees`.
8. Publicar con `publishOffer`, `bulkPublishOffer` o `publishOfferByInventoryItemGroup`.
9. Operar post-venta con `Fulfillment API`.

## Reglas transversales que conviene asumir en codigo

- Casi todos los `GET` aceptan `sell.inventory.readonly` o `sell.inventory`.
- Todas las operaciones de escritura requieren `sell.inventory`.
- Varias operaciones de `createOrReplace` o `update` son de reemplazo completo, no de parche parcial.
- Los endpoints bulk pueden devolver `207 Multi-Status`; no hay que asumir exito total.
- eBay limita las revisiones de una listing a `250` por dia calendario.
- Las listings creadas con Inventory API deben mantenerse desde Inventory API, no desde Trading API, Seller Hub u otra plataforma de edicion.
- Muchos campos son opcionales al crear borradores, pero pasan a ser bloqueantes al publicar.

## Fuentes oficiales base

- Methods index: `https://developer.ebay.com/api-docs/sell/inventory/resources/methods`
- Overview: `https://developer.ebay.com/api-docs/sell/inventory/overview.html`
- OpenAPI 3 JSON: `https://developer.ebay.com/api-docs/master/sell/inventory/openapi/3/sell_inventory_v1_oas3.json`
- Publish requirements: `https://developer.ebay.com/api-docs/sell/static/inventory/publishing-offers.html`
- Real-time inventory check: `https://developer.ebay.com/api-docs/sell/static/inventory/realtime-inventory-check.html`
- OAuth scopes guide: `https://developer.ebay.com/api-docs/static/oauth-scopes.html`
