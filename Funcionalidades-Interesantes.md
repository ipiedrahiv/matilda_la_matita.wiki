# Red if out of stock

Esta funcionalidad hace que las diferentes semillas aparezcan en rojo si no hay stock de ellas.

## Implementado en:

- resources/views/seed/list.blade.php -- Lineas 17 a 27

# Search bar

Esta funcionalidad permite buscar entre las semillas disponibles por nombre, vendedor y precio.

## Implementado en:

- resources/views/seed/list.blade.php -- Lineas 12 a 16
- app/Http/Controllers/SeedController.php -- Líneas 30 a 44

# PDF Invoice

Esta funcionalidad le permite al cliente descargar una copia en PDF de su orden y factura.

## Implementado en:
- resources/views/order/download.blade.php -- Linea 20
- public/js/script.js -- Líneas 70 a 72
- app/Httpo/Controllers/OrderController.php -- Líneas 30 a 38

# XML Inventory

Esta funcionalidad permite al administrador descargar una hoja de cálculos con todas las semillas actualmente disponibles.

## Implementado en:
- resources/views/admin/download.blade.php -- Linea 30
- public/js/script.js --Lineas 74 a 77
- app/Httpo/Controllers/AdminController.php -- Lineas 85 a 93

# 404 Error

Esta funcionalidad permite redireccionar a una vista el si la dirección es errónea.

## Implementado en:
- resources/views/errors/404.blade.php