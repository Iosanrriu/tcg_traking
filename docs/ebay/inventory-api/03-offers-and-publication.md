# Offers y publicacion

## Para que sirve este dominio

`offer` es el objeto comercial que conecta un `inventory_item` con un marketplace de eBay y finalmente se convierte en una listing activa.

## Endpoints del recurso `offer`

| Operacion | Metodo y path | Uso principal | Scope |
| --- | --- | --- | --- |
| `createOffer` | `POST /offer` | Crear un borrador de offer | `sell.inventory` |
| `bulkCreateOffer` | `POST /bulk_create_offer` | Crear hasta 25 borradores | `sell.inventory` |
| `getOffer` | `GET /offer/{offerId}` | Leer una offer | `readonly` o `full` |
| `getOffers` | `GET /offer` | Leer offers por `sku` | `readonly` o `full` |
| `updateOffer` | `PUT /offer/{offerId}` | Reemplazar una offer existente | `sell.inventory` |
| `deleteOffer` | `DELETE /offer/{offerId}` | Borrar offer o bajar la variante/listing asociada | `sell.inventory` |
| `getListingFees` | `POST /offer/get_listing_fees` | Simular fees para offers no publicadas | `readonly` o `full` |
| `publishOffer` | `POST /offer/{offerId}/publish` | Publicar una offer single-SKU | `sell.inventory` |
| `bulkPublishOffer` | `POST /bulk_publish_offer` | Publicar hasta 25 offers | `sell.inventory` |
| `publishOfferByInventoryItemGroup` | `POST /offer/publish_by_inventory_item_group` | Publicar listing multi-variacion | `sell.inventory` |
| `withdrawOffer` | `POST /offer/{offerId}/withdraw` | Terminar listing single-SKU sin borrar el objeto offer | `sell.inventory` |
| `withdrawOfferByInventoryItemGroup` | `POST /offer/withdraw_by_inventory_item_group` | Terminar listing multi-variacion sin borrar el grupo ni sus offers | `sell.inventory` |

## Minimo para crear un borrador

Tanto `createOffer` como `bulkCreateOffer` requieren como minimo:

- `sku`
- `marketplaceId`
- `format`

Eso alcanza para crear borradores, no necesariamente para publicar.

## Campos que deben quedar completos antes de publicar

### Campos propios del offer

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

### Dependencias que el offer arrastra

- El `sku` debe apuntar a un `inventory_item` completo y publicable.
- La `merchantLocationKey` debe apuntar a una `location` completa y publicable.
- Si es multi-SKU, el `inventory_item_group` tambien debe estar completo.

## Campos utiles del modelo `EbayOfferDetailsWithKeys`

- `availableQuantity`
- `categoryId`
- `format`
- `listingDescription`
- `listingDuration`
- `listingPolicies`
- `listingStartDate`
- `marketplaceId`
- `merchantLocationKey`
- `pricingSummary`
- `quantityLimitPerBuyer`
- `sku`
- `secondaryCategoryId`
- `charity`
- `tax`
- `extendedProducerResponsibility`
- `regulatory`

## Headers importantes

- `createOffer`, `bulkCreateOffer` y `updateOffer` requieren `Content-Type` y `Content-Language`.

## Comportamientos que importan al implementar

- `updateOffer` hace reemplazo completo del objeto offer.
- Antes de modificar una offer existente conviene hacer `getOffer` y reconstruir el payload completo.
- `getListingFees` solo sirve para `unpublished offers` y acepta hasta `250` `offerId`.
- `bulkPublishOffer` puede devolver `207`; una parte puede publicar y otra fallar.
- `publishOfferByInventoryItemGroup` publica todas las offers no publicadas asociadas al grupo.
- eBay indica que un mismo `SKU` hoy no puede ofrecerse en multiples marketplaces al mismo tiempo.
- El mismo `SKU` si puede coexistir como `auction` y `fixed-price`.

## Diferencia entre borrar y retirar

### `deleteOffer`

Usarlo cuando queremos eliminar el objeto offer o, si aplica, remover la variante/listing asociada.

- Si la offer no estaba publicada, se elimina definitivamente.
- Si estaba publicada y era single-SKU, termina la listing.
- Si era parte de multi-variacion, intenta remover esa variante de la listing y del grupo.
- Si esa variante ya tuvo ventas, eBay puede no permitir removerla del todo.

### `withdrawOffer`

Usarlo cuando queremos terminar la listing pero conservar la offer para relistar despues.

- La offer queda en estado no publicado.
- Para relistar, se vuelve a usar `publishOffer`.

## Real-time Inventory Check

Si queremos validar stock en checkout en tiempo real:

- eBay permite registrar un endpoint del merchant.
- Ese endpoint debe soportar multiples `SKU` y locations por request.
- El tiempo de respuesta esperado es `500 ms` o menos.
- La autenticacion del endpoint debe ser con usuario y password.
- La habilitacion se solicita por `DTS support ticket`.

## Recomendaciones de diseno

- Separar el ciclo de vida `draft -> validated -> published -> withdrawn`.
- Persistir `offerId` como identificador tecnico obligatorio para publish, update y delete.
- Validar localmente publish prerequisites antes de llamar `publishOffer`.
- Diferenciar claramente `delete` de `withdraw` en nuestra logica de negocio.

## Fuentes oficiales

- Methods index: `https://developer.ebay.com/api-docs/sell/inventory/resources/methods`
- OpenAPI 3 JSON: `https://developer.ebay.com/api-docs/master/sell/inventory/openapi/3/sell_inventory_v1_oas3.json`
- Publish requirements: `https://developer.ebay.com/api-docs/sell/static/inventory/publishing-offers.html`
- Real-time inventory check: `https://developer.ebay.com/api-docs/sell/static/inventory/realtime-inventory-check.html`
