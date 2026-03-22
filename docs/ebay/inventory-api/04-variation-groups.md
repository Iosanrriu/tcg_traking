# Variation groups

## Para que sirve este dominio

`inventory_item_group` existe para listings multi-SKU o multi-variacion. Agrupa SKUs relacionados por aspectos como color, talla u otras variantes.

## Endpoints del recurso `inventory_item_group`

| Operacion | Metodo y path | Uso principal | Scope |
| --- | --- | --- | --- |
| `createOrReplaceInventoryItemGroup` | `PUT /inventory_item_group/{inventoryItemGroupKey}` | Crear o reemplazar grupo de variaciones | `sell.inventory` |
| `getInventoryItemGroup` | `GET /inventory_item_group/{inventoryItemGroupKey}` | Leer grupo | `readonly` o `full` |
| `deleteInventoryItemGroup` | `DELETE /inventory_item_group/{inventoryItemGroupKey}` | Eliminar grupo | `sell.inventory` |

## Campos importantes para modelar

- Path: `inventoryItemGroupKey`
- Body principal:
  - `variantSKUs`
  - `aspects`
  - `description`
  - `imageUrls`
  - `title`
  - `subtitle`
  - `variesBy.aspectsImageVariesBy`
  - `variesBy.specifications[].name`
  - `variesBy.specifications[].values`
  - `videoIds`

## Campos que terminan siendo obligatorios para publicar

- `inventoryItemGroupKey`
- `variantSKUs`
- `aspects`
- `description`
- `imageUrls`
- `title`
- `variesBy.aspectsImageVariesBy`
- `variesBy.specifications[].name`
- `variesBy.specifications[].values`

## Imagenes y variantes

La guia de publicacion aclara dos reglas importantes:

- Antes de publicar debe existir al menos una imagen para la oferta multi-SKU.
- Las imagenes pueden vivir en `inventory_item_group.imageUrls` o en `inventory_item.product.imageUrls` de cada SKU.
- Si se usa `variesBy.aspectsImageVariesBy`, las imagenes deben ir en `inventory_item_group.imageUrls`.
- En ese caso, deberia existir una imagen representativa por variacion del aspecto principal.

## Relacion con offers

El flujo multi-variacion queda asi:

1. Crear los `inventory_item` de cada SKU.
2. Crear el `inventory_item_group`.
3. Crear las offers no publicadas asociadas a esos SKUs.
4. Publicar todo junto con `publishOfferByInventoryItemGroup`.

La descripcion oficial de `publishOfferByInventoryItemGroup` indica que publica todas las offers no publicadas asociadas al grupo.

## Comportamientos que importan al implementar

- `createOrReplaceInventoryItemGroup` es de reemplazo completo.
- Requiere `Content-Type` y `Content-Language`.
- Tambien aplica el limite de `250` revisiones por listing y por dia.
- Si una variante se elimina desde otros flujos, el grupo puede quedar desalineado y conviene releerlo.

## Recomendaciones de diseno

- Mantener `inventoryItemGroupKey` como clave tecnica estable del grupo.
- Validar que `variantSKUs` exista y que cada SKU tenga su `inventory_item` y su offer draft.
- Tratar la definicion de `variesBy` como contrato fuerte de UI y de catalogacion, no como dato accesorio.

## Fuentes oficiales

- Methods index: `https://developer.ebay.com/api-docs/sell/inventory/resources/methods`
- OpenAPI 3 JSON: `https://developer.ebay.com/api-docs/master/sell/inventory/openapi/3/sell_inventory_v1_oas3.json`
- Publish requirements: `https://developer.ebay.com/api-docs/sell/static/inventory/publishing-offers.html`
