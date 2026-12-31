# Storefront API: what visitors see (/docs/api/shopify/ShopifyController_storefront)

```json
{
  "paths": {
    "/api/v1/shopify/storefront/graphql": {
      "post": {
        "summary": "Storefront API: what visitors see",
        "description": "Sends one request to Shopify's [Storefront API](https://shopify.dev/docs/api/storefront): products, collections, search, carts, as a visitor of the shop sees them.\n\nIt is sent with the store's token when your app has a shop-front scope (`unauthenticated_*`). Without one it is sent without a token: a shop that is open to visitors still answers for products, collections, search, pages, blogs and carts, and one behind a password answers `Online Store channel is locked.`\n\n`data` is Shopify's own answer: `status`, `headers` and `body`. See the [Shopify guide](/docs/shopify#shopifys-other-graphql-apis).",
        "operationId": "ShopifyController_storefront",
        "tags": [
          "Shopify"
        ],
        "parameters": [
          {
            "name": "x-api-key",
            "in": "header",
            "description": "Your API key.",
            "required": true,
            "schema": {
              "type": "string"
            }
          },
          {
            "name": "Authorization",
            "in": "header",
            "description": "Bearer and the access token of the external user.",
            "required": true,
            "schema": {
              "type": "string"
            }
          }
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "type": "object",
                "required": [
                  "adAccountId",
                  "apiVersion",
                  "query"
                ],
                "properties": {
                  "adAccountId": {
                    "type": "string",
                    "description": "The connected, active store, in lower case.",
                    "examples": [
                      "your-store.myshopify.com"
                    ]
                  },
                  "apiVersion": {
                    "type": "string",
                    "description": "Shopify's API version.",
                    "examples": [
                      "2026-10"
                    ]
                  },
                  "query": {
                    "type": "string",
                    "description": "One GraphQL query or mutation."
                  },
                  "variables": {
                    "type": "object",
                    "description": "Its variables.",
                    "additionalProperties": true
                  },
                  "buyerIp": {
                    "type": "string",
                    "description": "The visitor's IP address, for a request that a visitor of the shop caused. Without it Shopify sees all visitors as one and may slow them down.",
                    "examples": [
                      "203.0.113.7"
                    ]
                  }
                }
              },
              "examples": {
                "default": {
                  "value": {
                    "adAccountId": "your-store.myshopify.com",
                    "apiVersion": "2026-10",
                    "query": "query Products($first: Int!) { products(first: $first) { nodes { title availableForSale priceRange { minVariantPrice { amount currencyCode } } } } }",
                    "variables": {
                      "first": 10
                    },
                    "buyerIp": "203.0.113.7"
                  }
                }
              }
            }
          }
        },
        "responses": {
          "200": {
            "description": "Shopify's answer, whatever its status.",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object"
                }
              }
            }
          },
          "400": {
            "description": "A field is missing or wrong; details says which."
          },
          "401": {
            "description": "The API key or the access token of the external user is missing, wrong or expired."
          },
          "404": {
            "description": "This user has no store connected."
          },
          "409": {
            "description": "Another store is connected, or the store is not activated."
          },
          "424": {
            "description": "The store has to sign in again."
          },
          "502": {
            "description": "Shopify gave no answer. A change may or may not have been applied."
          }
        }
      }
    }
  }
}
```