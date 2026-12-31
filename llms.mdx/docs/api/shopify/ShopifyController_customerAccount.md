# Customer Account API: one customer's own data (/docs/api/shopify/ShopifyController_customerAccount)

```json
{
  "paths": {
    "/api/v1/shopify/customer-account/graphql": {
      "post": {
        "summary": "Customer Account API: one customer's own data",
        "description": "Sends one request to Shopify's [Customer Account API](https://shopify.dev/docs/api/customer) as one customer of the store: profile, orders, addresses.\n\nIt needs that customer's own access token, from [Shopify's sign-in for customers](https://shopify.dev/docs/storefronts/headless/building-with-the-customer-account-api/authenticate-customers), which your service runs. Adlyfy finds the store's address for this API.\n\n`data` is Shopify's own answer: `status`, `headers` and `body`. See the [Shopify guide](/docs/shopify#shopifys-other-graphql-apis).",
        "operationId": "ShopifyController_customerAccount",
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
                  "accessToken",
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
                  "accessToken": {
                    "type": "string",
                    "description": "The customer's access token. Used for this request, never stored."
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
                    "accessToken": "shcat_...",
                    "query": "{ customer { firstName orders(first: 10) { nodes { name processedAt } } } }"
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
          "502": {
            "description": "Shopify gave no answer. A change may or may not have been applied, unless the message says that the request was not sent."
          }
        }
      }
    }
  }
}
```