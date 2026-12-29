# Get events about a Page or catalog (/docs/api/meta-webhooks/api/v1/meta/webhooks/objects/post)

```json
{
  "paths": {
    "/api/v1/meta/webhooks/objects": {
      "post": {
        "summary": "Get events about a Page or catalog",
        "deprecated": false,
        "description": "Subscribes the Meta app to a Page (lead forms) or a product catalog with the connected person's own access. Safe to call again. A catalog needs a business login.",
        "tags": [
          "Meta - Webhooks"
        ],
        "parameters": [
          {
            "name": "x-api-key",
            "in": "header",
            "description": "",
            "required": true,
            "schema": {
              "type": "string"
            }
          },
          {
            "name": "Authorization",
            "in": "header",
            "description": "",
            "required": true,
            "schema": {
              "type": "string"
            }
          }
        ],
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "type": "object",
                "properties": {
                  "object": {
                    "type": "string",
                    "enum": [
                      "page",
                      "catalog"
                    ]
                  },
                  "objectId": {
                    "type": "string"
                  }
                },
                "required": [
                  "object",
                  "objectId"
                ]
              },
              "examples": {
                "default": {
                  "value": {
                    "object": "page",
                    "objectId": "9876543210"
                  }
                }
              }
            }
          }
        },
        "responses": {
          "201": {
            "description": "",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object"
                },
                "examples": {
                  "default": {
                    "value": {
                      "success": true,
                      "data": {
                        "object": "page",
                        "objectId": "9876543210",
                        "status": "ACTIVE",
                        "lastError": null,
                        "confirmedAt": "2026-12-23T10:00:15.000Z"
                      }
                    }
                  }
                }
              }
            },
            "headers": {}
          }
        }
      }
    }
  }
}
```