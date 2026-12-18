## Epic Games Store - GraphQL: Catalog Namespace Page Slug

Resolves a namespace to its store product page slug. Used by `get_store_page_slug` (`{ namespace }`, `eglv2_lib::commands::store_content`, `api::store_content::parse_namespace_page_slug`) to open the store page of a library title; answers are memoized per session (`Page slug answered from the session memo`, `Store.PageSlugFromGateway`).

URL: https://store.epicgames.com/graphql \
Method: POST \
Auth Required: No

## Headers
`Content-Type`: application/json <br/>
`User-Agent`: EpicGamesLauncher/2 (+https://store.epicgames.com) <br/>

## Body
```json
{
  "operationName": "catalogNsQuery",
  "query": "query catalogNsQuery($namespace: String!) { Catalog { catalogNs(namespace: $namespace) { mappings(pageType: \"productHome\") { pageSlug } } } }",
  "variables": {
    "namespace": "fn"
  }
}
```

---

_Example Response_

```json
{
  "data": {
    "Catalog": {
      "catalogNs": {
        "mappings": [
          {
            "pageSlug": "fortnite"
          }
        ]
      }
    }
  }
}
```

The client reads `/data/Catalog/catalogNs/mappings` and takes `pageSlug`; none is `Store.NamespaceSlugMissing`. Tested live (December 2026, 0.137) with the body above: `200`.
