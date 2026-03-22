# Inventory Items

## Para que sirve este dominio

`inventory_item` es la ficha maestra por `SKU`. Aca vive la informacion del producto, condicion, cantidades y metadatos necesarios antes de crear un `offer`.

## Endpoints del recurso `inventory_item`

| Operacion | Metodo y path | Uso principal | Scope |
| --- | --- | --- | --- |
| `createOrReplaceInventoryItem` | `PUT /inventory_item/{sku}` | Crear o reemplazar un item por SKU | `sell.inventory` |
| `getInventoryItem` | `GET /inventory_item/{sku}` | Leer un item puntual | `readonly` o `full` |
| `getInventoryItems` | `GET /inventory_item` | Listar items con paginacion | `readonly` o `full` |
| `deleteInventoryItem` | `DELETE /inventory_item/{sku}` | Eliminar un item y efectos asociados | `sell.inventory` |
| `bulkCreateOrReplaceInventoryItem` | `POST /bulk_create_or_replace_inventory_item` | Alta o reemplazo de hasta 25 SKUs | `sell.inventory` |
| `bulkGetInventoryItem` | `POST /bulk_get_inventory_item` | Lectura de hasta 25 SKUs | `readonly` o `full` |
| `bulkUpdatePriceQuantity` | `POST /bulk_update_price_quantity` | Actualizar cantidad ship-to-home y precio/cantidad de offers asociadas | `sell.inventory` |

## Campos importantes para modelar

- Path: `sku`
- Body principal:
  - `availability.shipToLocationAvailability.quantity`
  - `availability.shipToLocationAvailability.availabilityDistributions`
  - `condition`
  - `conditionDescription`
  - `conditionDescriptors`
  - `packageWeightAndSize`
  - `product.title`
  - `product.description`
  - `product.aspects`
  - `product.imageUrls`
  - `product.brand`
  - `product.mpn`
  - `product.epid`
  - `product.upc`
  - `product.ean`
  - `product.isbn`
  - `product.subtitle`
  - `product.videoIds`

## Headers importantes

- `createOrReplaceInventoryItem`: requiere `Content-Type` y `Content-Language`.
- `bulkCreateOrReplaceInventoryItem`: requiere `Content-Type` y `Content-Language`.
- `bulkGetInventoryItem`: requiere `Content-Type`.
- `bulkUpdatePriceQuantity`: requiere `Content-Type`.

## Campos que terminan siendo obligatorios para publicar

- `sku`
- `availability.shipToLocationAvailability.quantity`
- `condition`
- `product.title`
- `product.description`
- `product.aspects`
- `product.imageUrls`

Nota importante:

- eBay aclara que la cantidad tambien puede definirse en el `offer`.
- Si `offer.availableQuantity` esta presente, esa cantidad pisa la del `inventory_item`.
- Antes de publicar, al menos una de las dos cantidades debe quedar bien definida.

## Comportamientos que importan al implementar

- `createOrReplaceInventoryItem` hace reemplazo completo del objeto actual.
- `bulkCreateOrReplaceInventoryItem` tambien reemplaza completamente cada item que ya exista.
- Antes de actualizar un item ya existente, conviene hacer `getInventoryItem` y reconstruir el payload completo.
- Si el item participa en listings activas, un update exitoso puede propagarse a esas listings.
- `bulkUpdatePriceQuantity` solo trabaja sobre un `SKU` por llamada, pero puede tocar hasta 25 offers asociadas a ese SKU.
- Los endpoints bulk pueden responder `207 Multi-Status`.
- eBay indica un limite de `250` revisiones por listing por dia calendario.

## Efectos secundarios de borrar un item

`deleteInventoryItem` no solo borra la ficha de inventario. Tambien puede:

- borrar offers no publicadas asociadas al SKU;
- terminar listings single-SKU asociadas al SKU;
- sacar ese SKU de una listing multi-variacion;
- sacar ese SKU de cualquier `inventory_item_group` donde pertenezca.

## Recomendaciones de diseno

- Guardar `sku` como clave de negocio estable.
- Tratar `createOrReplace` como operacion idempotente de reemplazo, no como merge.
- Separar en codigo la capa de producto (`inventory_item`) de la capa comercial (`offer`).
- Procesar respuestas bulk item por item, nunca como un unico booleano.

## Fuentes oficiales

- Methods index: `https://developer.ebay.com/api-docs/sell/inventory/resources/methods`
- OpenAPI 3 JSON: `https://developer.ebay.com/api-docs/master/sell/inventory/openapi/3/sell_inventory_v1_oas3.json`
- Publish requirements: `https://developer.ebay.com/api-docs/sell/static/inventory/publishing-offers.html`
