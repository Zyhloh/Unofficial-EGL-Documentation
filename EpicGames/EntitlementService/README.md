# Hosts

This are some (not all) Hosts that you can access the Entitlement Service from

- entitlement-public-service-prod08.ol.epicgames.com
- entitlement-public-service-gamedev.ol.epicgames.net

<br/>

Recommended Hosts:

- entitlement-public-service-prod08.ol.epicgames.com

<br/>

Both hosts are in the launcher's environment table (`entitlement` key), but no `/entitlement/api/...` path is present in the 0.95.1 binary, and still none in 0.137. Ownership checks after a purchase or free-entitlement acquire (`eglv2_lib::entitlement::verify_grant`, `eglv2_lib::api::purchase::probe_owned_catalog_items_in_namespaces`: "Product entitlement confirmed in library", `Entitlement.NotYetVisible`) are done by re-reading the library ([Library Items](../LibraryService/Library/Items.md)), not by calling this service. Free grants go through the [Order Processor](../OrderProcessorService/Orders/QuickPurchase.md) or, Added in 0.137, the [Purchase Service](../PurchaseService/Purchase/QuickPurchase.md).
