# Shipping Partner Platform API: labels, rates, tracking (/docs/api/shopify/ShopifyController_shippingPartner)

```json
{
  "paths": {
    "/api/v1/shopify/shipping-partner/graphql": {
      "post": {
        "summary": "Shipping Partner Platform API: labels, rates, tracking",
        "description": "Sends one request to Shopify's [Shipping Partner Platform API](https://shopify.dev/docs/api/shipping-partner-platform). Adlyfy signs it with the secret of the Shopify app you registered in the portal. No store is needed.\n\nOnly for an app that Shopify has invited as a shipping partner; it refuses every other app.\n\n`data` is Shopify's own answer: `status`, `headers` and `body`. See the [Shopify guide](/docs/shopify#shopifys-other-graphql-apis).",
        "operationId": "ShopifyController_shippingPartner",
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
                  "appId",
                  "providerId",
                  "apiVersion",
                  "query"
                ],
                "properties": {
                  "appId": {
                    "type": "string",
                    "description": "Your app's number, the last one in its address in the Dev Dashboard. Not its client ID.",
                    "examples": [
                      "12344"
                    ]
                  },
                  "providerId": {
                    "type": "string",
                    "description": "The provider ID that Shopify's shipping team gave you.",
                    "examples": [
                      "42"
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
                  }
                }
              },
              "examples": {
                "default": {
                  "value": {
                    "appId": "12344",
                    "providerId": "42",
                    "apiVersion": "2026-10",
                    "query": "{ appCarriers(first: 20) { edges { node { id carrier { id name } } } } }"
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