# Partner API: your own Partner organization (/docs/api/shopify/ShopifyController_partner)

```json
{
  "paths": {
    "/api/v1/shopify/partner/graphql": {
      "post": {
        "summary": "Partner API: your own Partner organization",
        "description": "Sends one request to Shopify's [Partner API](https://shopify.dev/docs/api/partner): your organization's apps, installs, charges and payouts. No store is needed.\n\nThe token is the one of a Partner API client, made in the Dev Dashboard under Organization settings, Users, Security. Shopify allows four requests a second.\n\n`data` is Shopify's own answer: `status`, `headers` and `body`. See the [Shopify guide](/docs/shopify#shopifys-other-graphql-apis).",
        "operationId": "ShopifyController_partner",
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
                  "partnerId",
                  "apiVersion",
                  "accessToken",
                  "query"
                ],
                "properties": {
                  "partnerId": {
                    "type": "string",
                    "description": "The number in the address of your Partner Dashboard.",
                    "examples": [
                      "1234567"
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
                    "description": "The access token of your Partner API client. Used for this request, never stored."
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
                    "partnerId": "1234567",
                    "apiVersion": "2026-10",
                    "accessToken": "prtapi_...",
                    "query": "{ transactions(first: 20, types: [APP_SUBSCRIPTION_SALE]) { edges { node { id createdAt } } } }"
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