# Shop Partners API: the Shop app's side of your app (/docs/api/shopify/ShopifyController_shopPartners)

```json
{
  "paths": {
    "/api/v1/shopify/shop-partners/graphql": {
      "post": {
        "summary": "Shop Partners API: the Shop app's side of your app",
        "description": "Sends one request to Shopify's [Shop Partners API](https://shopify.dev/docs/api/shop-partners/latest): access tokens of Shop users, your app's custom data, videos.\n\nAdlyfy signs it with the client ID and secret of the Shopify app you registered in the portal. The app needs the scope `shop_app:oauth`. No store is needed, and Shopify has one version of this API only.\n\n`data` is Shopify's own answer: `status`, `headers` and `body`. See the [Shopify guide](/docs/shopify#shopifys-other-graphql-apis).",
        "operationId": "ShopifyController_shopPartners",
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
                  "query"
                ],
                "properties": {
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
                    "query": "mutation { fetchTokensForUser(publicId: \"PUBLIC_ID_OF_THE_USER\") { accessToken expiresIn tokenType scope } }"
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
          "403": {
            "description": "You have no Shopify app registered, or your app in Adlyfy is limited to a list of stores: this API reaches beyond that list."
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