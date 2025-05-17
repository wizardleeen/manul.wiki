# API Overview

## Name-to-Path Conversion
Convert names (e.g., foo.bar.BazService) to paths (e.g., foo/bar/baz-service):

1.   Replace dots with slashes.
2.   Convert `CamelCase` to lowercase-hypenated.

## API Data Types

| Type(s)        | API Representation         |
| :---------------------- | :------------------------- |
| `byte`, `short`, `int`, `long`, `float`, `double` | Number    |
| `bool`                  | Boolean   |
| `char`, `string`        | String     |
| `object`                | Object     |
| `array`                 | Array       |
| `reference`             | ID String  |
| `child objects`         | Array of Objects         |

# Endpoints
All endpoints require an `X-App-ID: <app-id>` header. Responses use the [Result Schema](#result-schema).

## Object Creation

* **`PUT /api/<class-path>`**
* **Request Body:** Constructor arguments and child objects.
    * Example: `PUT /org/kiwi/demo/order`
        ```json
        {
           "price": 14000,
           "Item": [
              {
                 "product": "<product-id>"
                 "quantity": 1
              }
           ]
        }
        ```

## Object Retrieval
* **`GET /api/<object-id>`**
* **Response:** `Result<object>` (data contains public fields and child objects).
    * Example: `GET /api/<order-id>`
        ```json
        {
            "price": 14000,
            "confirmed": false,
            "Item": [
                {
                    "product": "<product-id>"
                    "quantity": 1
                }
            ]
        }
        ```

## Method Invocation
*   **`POST /api/<receiver>/<method-name>`**
    *   `<receiver>`: Object ID (instance methods), Bean Name (bean methods), or Class Path (static methods).
*   **Request Body (JSON):** Method arguments.
*   **Response:** `Result<any>` (data is the method's return value, see [API Data Types](#api-data-types)).
    *   Example: `POST /api/<product-id>/reduce-stock`
          ```json
          { 
              "quantity": 1
          }
          ```
          ```json
          { 
              "code": 0 
          }
          ```

# Result Schema
| Field | Type | Description |
| :--- | :------- | :------ |
| `code`  | `int`| `0` for success, non-zero for failure |
| `message` | `string` | | 
| `data` | `T` | |










