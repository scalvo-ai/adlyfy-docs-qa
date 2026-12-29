# List what gets webhook events (/docs/api/meta-webhooks/api/v1/meta/webhooks/objects/get)

```json
{
  "paths": {
    "/api/v1/meta/webhooks/objects": {
      "get": {
        "summary": "List what gets webhook events",
        "deprecated": false,
        "description": "The ad accounts, Pages and catalogs this user's Meta connection gets webhook events about. See the Webhooks guide.",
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
        "responses": {
          "200": {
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
                      "count": 1,
                      "data": [
                        {
                          "object": "ad_account",
                          "objectId": "1234567890",
                          "status": "ACTIVE",
                          "lastError": null,
                          "confirmedAt": "2026-12-23T10:00:15.000Z"
                        }
                      ]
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