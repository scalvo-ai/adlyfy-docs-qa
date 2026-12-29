# Stop events about a Page or catalog (/docs/api/meta-webhooks/api/v1/meta/webhooks/objects/object/objectid/delete)

```json
{
  "paths": {
    "/api/v1/meta/webhooks/objects/{object}/{objectId}": {
      "delete": {
        "summary": "Stop events about a Page or catalog",
        "deprecated": false,
        "description": "An ad account stops when you deactivate it.",
        "tags": [
          "Meta - Webhooks"
        ],
        "parameters": [
          {
            "name": "object",
            "in": "path",
            "description": "page or catalog",
            "required": true,
            "schema": {
              "type": "string"
            }
          },
          {
            "name": "objectId",
            "in": "path",
            "description": "Meta's id of it",
            "required": true,
            "schema": {
              "type": "string"
            }
          },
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
                      "success": true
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