## Store Content Service - Content: Product Mapping

Namespace to store slug map. `get_store_product_art` (`{ namespace }`) uses it to find the product page of a library title (`eglv2_lib::api::store_content::fetch_product_mapping`, cached in `cache/<env>/product-mapping-cache.json`, on Linux `~/.local/share/com.epicgames.eglv2/cache/prod/product-mapping-cache.json`). `get_store_page_slug` resolves slugs through [Catalog Namespace Page Slug](../../../EpicGamesStore/GraphQL/CatalogNs.md) instead.

URL: https://store-content.ak.epicgames.com/api/content/productmapping \
Method: GET \
Auth Required: No

---

_Example Response_

```json
{
  "fn": "fortnite",
  "crab": "satisfactory",
  "min": "hades",
  "ark": "ark"
}
```

Tested live (December 2026, 0.137): `200`, 1283 entries.
