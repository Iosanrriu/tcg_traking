# Product compatibility

## Para que sirve este dominio

`product_compatibility` permite asociar a un `SKU` una lista de productos o vehiculos compatibles. La documentacion oficial indica que hoy esta pensado principalmente para partes y accesorios automotrices.

## Endpoints del recurso `product_compatibility`

| Operacion | Metodo y path | Uso principal | Scope |
| --- | --- | --- | --- |
| `createOrReplaceProductCompatibility` | `PUT /inventory_item/{sku}/product_compatibility` | Crear o reemplazar la lista de compatibilidad del SKU | `sell.inventory` |
| `getProductCompatibility` | `GET /inventory_item/{sku}/product_compatibility` | Leer compatibilidades del SKU | `readonly` o `full` |
| `deleteProductCompatibility` | `DELETE /inventory_item/{sku}/product_compatibility` | Eliminar compatibilidades del SKU | `sell.inventory` |

## Reglas importantes

- La compatibilidad se ata a un `inventory_item` por `sku`.
- La creacion o reemplazo requiere `Content-Type` y `Content-Language`.
- El soporte actual esta acotado a categorias de partes y accesorios automotrices, aunque eBay deja abierta la puerta a mas categorias en el futuro.

## Orden sugerido en un flujo real

1. Crear o actualizar el `inventory_item`.
2. Asociar `product_compatibility` si la categoria lo requiere.
3. Crear el `offer`.
4. Publicar.

## Recomendaciones de diseno

- Modelar compatibilidades como un subrecurso especializado del SKU.
- No mezclar la logica automotriz con el flujo general de publicacion si la categoria no lo necesita.
- Releer compatibilidades antes de reemplazarlas si queremos evitar perdida accidental de datos.

## Fuentes oficiales

- Methods index: `https://developer.ebay.com/api-docs/sell/inventory/resources/methods`
- OpenAPI 3 JSON: `https://developer.ebay.com/api-docs/master/sell/inventory/openapi/3/sell_inventory_v1_oas3.json`
