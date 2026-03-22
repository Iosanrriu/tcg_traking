# Listing migration y location mapping

## 1. Migracion desde listings existentes

### Endpoint

| Operacion | Metodo y path | Uso principal | Scope |
| --- | --- | --- | --- |
| `bulkMigrateListing` | `POST /bulk_migrate_listing` | Convertir listings activas de eBay al modelo Inventory API | `sell.inventory` |

### Lo que hace

Cuando una migracion resulta exitosa, eBay crea los objetos Inventory API equivalentes:

- `inventory location`
- `inventory item`
- `offer`
- `inventory item group` si la listing era multi-variacion
- `product compatibility` si corresponde a una listing automotriz con lista de compatibilidad

### Restricciones importantes

- La request acepta entre `1` y `5` listings por llamada.
- No toda listing activa es elegible para migracion.
- La documentacion oficial remite a la Selling Integration Guide para reglas adicionales de elegibilidad.
- La respuesta puede ser `200` o `207`, asi que hay que procesar resultados por listing.

### Recomendaciones

- Tratar la migracion como ingestion controlada, no como operacion trivial.
- Persistir el mapeo entre `listingId` legado y los nuevos ids de Inventory API.
- Validar manualmente los primeros casos antes de automatizar lotes grandes.

## 2. Mapeo de fulfillment locations a una listing

### Endpoints

| Operacion | Metodo y path | Uso principal | Scope |
| --- | --- | --- | --- |
| `createOrReplaceSkuLocationMapping` | `PUT /listing/{listingId}/sku/{sku}/locations` | Asociar fulfillment centers a un SKU dentro de una listing | `sell.inventory` |
| `getSkuLocationMapping` | `GET /listing/{listingId}/sku/{sku}/locations` | Leer locations mapeadas a un SKU | `readonly` o `full` |
| `deleteSkuLocationMapping` | `DELETE /listing/{listingId}/sku/{sku}/locations` | Quitar mappings de un SKU dentro de una listing | `sell.inventory` |

### Para que sirve

eBay usa este mapeo para estimar fechas de entrega mas precisas usando metadata de fulfillment centers.

La propia descripcion oficial agrega una limitacion importante:

- La mejora de estimated delivery dates hoy esta soportada para fulfillment centers basados en EE. UU. que envian domestically dentro de EE. UU.

### Modelo relevante

- Path:
  - `listingId`
  - `sku`
- Body:
  - `locations[]`
- Nota de capacidad:
  - eBay indica que solo las primeras `50` locations mapeadas a un SKU seran consideradas para el calculo de entrega.

### Reglas operativas

- En listings multi-variacion, el mapeo es por SKU; no existe una lectura o borrado masivo por toda la listing.
- Si queremos borrar mappings de una listing multi-variacion completa, hay que hacerlo SKU por SKU.
- Si no existen mappings para el SKU consultado, `getSkuLocationMapping` puede devolver `404`.

## Fuentes oficiales

- Methods index: `https://developer.ebay.com/api-docs/sell/inventory/resources/methods`
- OpenAPI 3 JSON: `https://developer.ebay.com/api-docs/master/sell/inventory/openapi/3/sell_inventory_v1_oas3.json`
