# Payments Apps API: payment sessions (/docs/api/shopify/ShopifyController_paymentsApps)

```json
{
  "paths": {
    "/api/v1/shopify/payments-apps/graphql": {
      "post": {
        "summary": "Payments Apps API: payment sessions",
        "description": "Sends one request to Shopify's [Payments Apps API](https://shopify.dev/docs/api/payments-apps) with the store's token: resolve, reject or hold payments, refunds, captures and voids.\n\nOnly for an app that Shopify has [approved as a payments app](https://shopify.dev/docs/apps/build/payments/payments-extension-review); it refuses every other app.\n\n`data` is Shopify's own answer: `status`, `headers` and `body`. See the [Shopify guide](/docs/shopify#shopifys-other-graphql-apis).",
        "operationId": "ShopifyController_paymentsApps",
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
                  }
                }
              },
              "examples": {
                "default": {
                  "value": {
                    "adAccountId": "your-store.myshopify.com",
                    "apiVersion": "2026-10",
                    "query": "mutation Resolve($id: ID!) { paymentSessionResolve(id: $id) { paymentSession { id } userErrors { field message } } }",
                    "variables": {
                      "id": "gid://shopify/PaymentSession/PAYMENT_SESSION_ID"
                    }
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