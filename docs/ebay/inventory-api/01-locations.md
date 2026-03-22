# Locations

## Para que sirve este dominio

Todo `offer` necesita una `inventory location`. Sin al menos una location valida no se puede publicar una listing.

## Endpoints del recurso `location`

| Operacion | Metodo y path | Uso principal | Scope |
| --- | --- | --- | --- |
| `createInventoryLocation` | `POST /location/{merchantLocationKey}` | Crear location nueva | `sell.inventory` |
| `getInventoryLocation` | `GET /location/{merchantLocationKey}` | Leer una location | `readonly` o `full` |
| `getInventoryLocations` | `GET /location` | Listar locations con `limit` y `offset` | `readonly` o `full` |
| `updateInventoryLocation` | `POST /location/{merchantLocationKey}/update_location_details` | Actualizar detalles de una location existente | `sell.inventory` |
| `disableInventoryLocation` | `POST /location/{merchantLocationKey}/disable` | Deshabilitar una location | `sell.inventory` |
| `enableInventoryLocation` | `POST /location/{merchantLocationKey}/enable` | Rehabilitar una location | `sell.inventory` |
| `deleteInventoryLocation` | `DELETE /location/{merchantLocationKey}` | Eliminar una location | `sell.inventory` |

## Campos importantes para modelar

- Path: `merchantLocationKey`
- Body principal:
  - `location.address`
  - `location.geoCoordinates`
  - `locationTypes`
  - `name`
  - `phone`
  - `timeZoneId`
  - `operatingHours`
  - `specialHours`
  - `merchantLocationStatus`
  - `fulfillmentCenterSpecifications`
  - `locationWebUrl`
  - `locationInstructions`
  - `locationAdditionalInformation`

## Lo minimo para publicar ofertas

La guia oficial exige:

- `merchantLocationKey`
- `location.address` con una de estas opciones:
  - `city` + `stateOrProvince` + `country`
  - `postalCode` + `country`

## Comportamientos que importan al implementar

- `createInventoryLocation` requiere `Content-Type: application/json`.
- `getInventoryLocations` pagina con `limit` y `offset`.
- `disableInventoryLocation` y `deleteInventoryLocation` no bajan listings activas, pero bloquean modificaciones posteriores sobre ofertas asociadas.
- eBay indica que la eliminacion no esta soportada para `fulfillment center locations`; en ese caso se debe usar `disableInventoryLocation`.
- `updateInventoryLocation` permite actualizar varios campos textuales repetidamente.
- Para `fulfillment center` hay restricciones de mutabilidad en la direccion:
  - si la location ya es fulfillment center, la direccion no se puede cambiar libremente.
  - si una warehouse se convierte en fulfillment center, la direccion puede ajustarse en esa misma transicion una sola vez.

## Sugerencia de diseno de cliente

- Mantener `merchantLocationKey` como id canonico interno del lado de nuestra app.
- Releer la location antes de flujos delicados de update si hay riesgo de drift.
- Tratar `disable` y `enable` como cambios de estado, no como borrado logico local.

## Fuentes oficiales

- Methods index: `https://developer.ebay.com/api-docs/sell/inventory/resources/methods`
- Overview: `https://developer.ebay.com/api-docs/sell/inventory/overview.html`
- OpenAPI 3 JSON: `https://developer.ebay.com/api-docs/master/sell/inventory/openapi/3/sell_inventory_v1_oas3.json`
- Publish requirements: `https://developer.ebay.com/api-docs/sell/static/inventory/publishing-offers.html`
