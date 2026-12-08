# MageSuite_InStorePickup

## Overview

- Module: `MageSuite_InStorePickup`
- Namespace: `MageSuite\InStorePickup`
- Package: `creativestyle/magesuite-in-store-pickup`
- GitLab repo: `magesuite/in-store-pickup`
- Project: reusable MageSuite module
- Depends on (none declared in `module.xml`, see Known inaccuracies):
  - `Magento_InventoryInStorePickupApi` / `Magento_InventoryInStorePickup`: `Model\SearchResult\Extractor`, which it plugs into
  - `Magento_InventoryInStorePickupSales`: the order extension attribute `pickup_location_code`
  - `Magento_Inventory`, `Magento_InventoryReservations`: tables `inventory_source_item`, `inventory_reservation`
  - `Magento_Checkout`, `Magento_Quote`, `Magento_Sales`
- Admin config: MageSuite tab, section `in_store_pickup`
- ACL: `MageSuite_InStorePickup::configuration`
- Config reader: `Helper/Configuration.php`

## Summary

Extends Magento's MSI in-store pickup: optionally hides pickup locations (sources) that cannot supply every item of the customer's cart in the requested quantity, taking into account stock already reserved by other pickup orders at that source. To make those reservations attributable to a source, it copies the chosen pickup location code onto `sales_order.pickup_location_code`.

## Features

### 1. Copy pickup location code to the order

- Entry: `Observer/SavePickupLocationCodeInOrder.php`, event `sales_model_service_quote_submit_before`, global `etc/events.xml`
- DB: `sales_order.pickup_location_code` (varchar 32)
- Logic:
  - copies the order extension attribute `pickup_location_code` into the column; nothing for non-pickup orders
- Gotchas:
  - Magento itself keeps the code in `inventory_pickup_location_order`; this column is a denormalised copy used only by the reservation query below

### 2. Show only sources with all cart items in stock (TT-1097 for reservations)

- Entry: `Plugin/InventoryInStorePickupApi/Model/SearchResult/Extractor/FilterSourcesByQuoteItemsQuantities.php`, `afterGetSources` on `Magento\InventoryInStorePickupApi\Model\SearchResult\Extractor`, global `etc/di.xml`, sortOrder 10; stock query in `Model/ResourceModel/Source.php`
- Config: `in_store_pickup/general/display_only_sources_with_all_cart_items_in_stock`, default `0`
- Logic:
  - quote from `checkoutSession->getQuoteId()` loaded through the repository (not `getQuote()`, which caused a locked-quote issue); no quote or empty quote = no filtering
  - cart qty per SKU from `getAllItems()`; a source stays only when every SKU has an enabled source item with `quantity + reservations >= cart qty`
  - only reservations of orders that have `sales_order.pickup_location_code` are counted, and they are charged to that pickup location as source code; reservations of normal (shipping) orders are ignored, since they belong to a stock, not a source
  - reservation metadata (`object_increment_id`) is decoded in PHP for all reservations of the cart SKUs
- Gotchas:
  - the plugin removes sources by array key and assumes the keys are source codes; that holds for `$sourcesSearchResult->getItems()` (collection keyed by `source_code`), but Magento's `DistanceBased` strategy (used when the search request has an area) returns a `usort`ed list with numeric keys, so with the option on every source would be removed in that case
  - `getAllItems()` contains parent and child items under the same SKU for configurables; the last one wins, which may be the child with qty 1 instead of the ordered qty (unverified, no test)
  - a bundle's parent SKU has no source item, so a cart with a bundle hides all sources (unverified, no test)
  - DB errors in the stock queries are swallowed and return "nothing available", which hides all sources
  - the option is read without scope, so only the default-scope value applies, although the field is shown on website and store view
  - `MageSuite_StoreLocator` builds its own pickup location list and does not depend on this module

## Known inaccuracies

- `etc/module.xml` has no `<sequence>` at all, although the module plugs into MSI in-store pickup classes and adds a column to `sales_order`
- the module has no `etc/db_schema_whitelist.json`
- TT-1097 was not readable in Jira; its purpose (stock reservations) is taken from the commit message

## Tests

- `Test/Integration/Model/ResourceModel/SourceTest.php`: availability with no, low and high reservations
- `Test/Integration/Plugin/InventoryStorePickupApi/.../FilterSourcesByQuoteItmesQuantitiesTest.php`: option off, product in one source, product in no source; sources are passed as an array keyed by source code
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-in-store-pickup/Test/` (run as in `mgs-cli`)
- Not covered: the distance-sorted (numeric-key) source list, configurable and bundle products, the observer
