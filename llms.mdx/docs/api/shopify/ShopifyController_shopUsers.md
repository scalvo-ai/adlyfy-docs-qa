# Shop Users API: one user of the Shop app (/docs/api/shopify/ShopifyController_shopUsers)

```json
{
  "paths": {
    "/api/v1/shopify/shop-users/graphql": {
      "post": {
        "summary": "Shop Users API: one user of the Shop app",
        "description": "Sends one request to Shopify's [Shop Users API](https://shopify.dev/docs/api/shop-users/latest) as one user of the Shop app: profile and your app's custom data.\n\nIt needs that user's own access token, from `fetchTokensForUser` of the Shop Partners API. No store is needed, and Shopify has one version of this API only.\n\n`data` is Shopify's own answer: `status`, `headers` and `body`. See the [Shopify guide](/docs/shopify#shopifys-other-graphql-apis).",
        "operationId": "ShopifyController_shopUsers",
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
                  "accessToken",
                  "query"
                ],
                "properties": {
                  "accessToken": {
                    "type": "string",
                    "description": "The Shop user's access token. Used for this request, never stored."
                  },
                  "query": {
                    "type": "string",
                    "description": "One GraphQL query or mutation."
                  },
                  "variables": {
                    "type": "object",
                    "description": "Its variables.",
                    "additionalProperties": true
                  }
                }
              },
              "examples": {
                "default": {
                  "value": {
                    "accessToken": "USER_ACCESS_TOKEN",
                    "query": "{ user { sub name email } }"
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
          "502": {
            "description": "Shopify gave no answer. A change may or may not have been applied."
          }
        }
      }
    }
  }
}
```