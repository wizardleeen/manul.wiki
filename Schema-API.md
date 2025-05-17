# Schema API

## Endpoint
* GET /schema
* Result: [Result](#Result)

## Schema

### Result
* code: int
> 0 for success, non-zero for failure
* message: string
* data: [Response](#Response)

### Response
* classes: [Class](#Class)[]

### Class
* access: string
> values: public, private, protected, package
* tag: string
> values: class, interface, enum, value, bean
* isAbstract: bool
* name: string
* quanlifiedName: string
> Example: foo.bar.Baz
* superTypes: [ClassType](#ClassType)[]
* constructor: [Constructor](#Constructor)
* fields: [Field](#Field)[]
* methods: [Method](#Method)[]
* classes: [Class](#Class)[]
* enumConstants: [EnumConstant](#EnumConstant)[]

### Constructor
* parameters: [Parameter](#Parameter)[]

### Field
* access: string
* name: string
* type: [Type](#Type)

### Method
* access: string
* abstract: bool
* name: string
* parameters: [Parameter](#Parameter)[]
* returnType: [Type](#Type)

### EnumConstant
* name: string

### Parameter
* name: string
* type: [Type](#Type)

### Type
> Subtypes: [PrimitiveType](#PrimitiveType), [ClassType](#ClassType), [ArrayType](#ArrayType), [UnionType](#UnionType)
* kind: string
> Indicates the specific subtype

### PrimitiveType
* kind: string
> value: primitive
* name: string
> values: byte, short, int, long, float, double, boolean, char, string, never, any, null

### ClassType
* kind: string
> value: class
* qualifiedName: string

### ArrayType
* kind: string
> value: array
* elementType: [Type](#Type)

### UnionType
* kind: string
> value: union
* alternatives: [Type](#Type)[]

## Example

### Kiwi Code
```kotlin
class Product(
    var name: string,
    var price: double,
    var stock: int,
    var category: Category
) {

    priv fn __category__() -> Category {
        return Category.OTHER
    }

    fn reduceStock(quantity: int) {
        require(stock >= quantity, "Out of stock")
        stock -= quantity
    }

}

bean OrderService {

    fn placeOrder(products: Product[]) -> Order {
        val price = products.map<double>(p -> p.price).sum()
        val order = Order(price)
        products.forEach(p -> {
            p.reduceStock(1)
            order.Item(p, 1)
        })
        return order
    }

}

class Order(val price: double) {

    class Item(
        val product: Product,
        val quantity: int
    )

}

enum Category {
    ELECTRONICS,
    CLOTHING,
    OTHER

;
}
```

### Schema Response
```json
{
  "code": 0,
  "data": {
    "classes": [
      {
        "access": "public",
        "tag": "class",
        "isAbstract": false,
        "name": "Product",
        "qualifiedName": "Product",
        "superTypes": [],
        "constructor": {
          "parameters": [
            {
              "name": "name",
              "type": {
                "name": "string",
                "kind": "primitive"
              }
            },
            {
              "name": "price",
              "type": {
                "name": "double",
                "kind": "primitive"
              }
            },
            {
              "name": "stock",
              "type": {
                "name": "int",
                "kind": "primitive"
              }
            },
            {
              "name": "category",
              "type": {
                "qualifiedName": "Category",
                "kind": "class"
              }
            }
          ]
        },
        "fields": [
          {
            "access": "public",
            "name": "name",
            "type": {
              "name": "string",
              "kind": "primitive"
            }
          },
          {
            "access": "public",
            "name": "price",
            "type": {
              "name": "double",
              "kind": "primitive"
            }
          },
          {
            "access": "public",
            "name": "stock",
            "type": {
              "name": "int",
              "kind": "primitive"
            }
          },
          {
            "access": "public",
            "name": "category",
            "type": {
              "qualifiedName": "Category",
              "kind": "class"
            }
          }
        ],
        "methods": [
          {
            "access": "private",
            "isAbstract": false,
            "name": "__category__",
            "parameters": [],
            "returnType": {
              "qualifiedName": "Category",
              "kind": "class"
            }
          },
          {
            "access": "public",
            "isAbstract": false,
            "name": "reduceStock",
            "parameters": [
              {
                "name": "quantity",
                "type": {
                  "name": "int",
                  "kind": "primitive"
                }
              }
            ],
            "returnType": {
              "name": "void",
              "kind": "primitive"
            }
          }
        ],
        "classes": [],
        "enumConstants": []
      },
      {
        "access": "public",
        "tag": "enum",
        "isAbstract": false,
        "name": "Category",
        "qualifiedName": "Category",
        "superTypes": [
          {
            "qualifiedName": "java.lang.Enum",
            "kind": "class"
          }
        ],
        "constructor": {
          "parameters": [
            {
              "name": "enum$name",
              "type": {
                "name": "string",
                "kind": "primitive"
              }
            },
            {
              "name": "enum$ordinal",
              "type": {
                "name": "int",
                "kind": "primitive"
              }
            }
          ]
        },
        "fields": [],
        "methods": [
          {
            "access": "public",
            "isAbstract": false,
            "name": "values",
            "parameters": [],
            "returnType": {
              "elementType": {
                "qualifiedName": "Category",
                "kind": "class"
              },
              "kind": "array"
            }
          },
          {
            "access": "public",
            "isAbstract": false,
            "name": "valueOf",
            "parameters": [
              {
                "name": "name",
                "type": {
                  "alternatives": [
                    {
                      "name": "string",
                      "kind": "primitive"
                    },
                    {
                      "name": "null",
                      "kind": "primitive"
                    }
                  ],
                  "kind": "union"
                }
              }
            ],
            "returnType": {
              "alternatives": [
                {
                  "qualifiedName": "Category",
                  "kind": "class"
                },
                {
                  "name": "null",
                  "kind": "primitive"
                }
              ],
              "kind": "union"
            }
          },
          {
            "access": "public",
            "isAbstract": false,
            "name": "__init_ELECTRONICS__",
            "parameters": [],
            "returnType": {
              "qualifiedName": "Category",
              "kind": "class"
            }
          },
          {
            "access": "public",
            "isAbstract": false,
            "name": "__init_CLOTHING__",
            "parameters": [],
            "returnType": {
              "qualifiedName": "Category",
              "kind": "class"
            }
          },
          {
            "access": "public",
            "isAbstract": false,
            "name": "__init_OTHER__",
            "parameters": [],
            "returnType": {
              "qualifiedName": "Category",
              "kind": "class"
            }
          }
        ],
        "classes": [],
        "enumConstants": [
          {
            "name": "ELECTRONICS"
          },
          {
            "name": "CLOTHING"
          },
          {
            "name": "OTHER"
          }
        ]
      },
      {
        "access": "public",
        "tag": "class",
        "isAbstract": false,
        "name": "Order",
        "qualifiedName": "Order",
        "superTypes": [],
        "constructor": {
          "parameters": [
            {
              "name": "price",
              "type": {
                "name": "double",
                "kind": "primitive"
              }
            }
          ]
        },
        "fields": [
          {
            "access": "public",
            "name": "price",
            "type": {
              "name": "double",
              "kind": "primitive"
            }
          }
        ],
        "methods": [],
        "classes": [
          {
            "access": "public",
            "tag": "class",
            "isAbstract": false,
            "name": "Item",
            "qualifiedName": "Order.Item",
            "superTypes": [],
            "constructor": {
              "parameters": [
                {
                  "name": "product",
                  "type": {
                    "qualifiedName": "Product",
                    "kind": "class"
                  }
                },
                {
                  "name": "quantity",
                  "type": {
                    "name": "int",
                    "kind": "primitive"
                  }
                }
              ]
            },
            "fields": [
              {
                "access": "public",
                "name": "product",
                "type": {
                  "qualifiedName": "Product",
                  "kind": "class"
                }
              },
              {
                "access": "public",
                "name": "quantity",
                "type": {
                  "name": "int",
                  "kind": "primitive"
                }
              }
            ],
            "methods": [],
            "classes": [],
            "enumConstants": []
          }
        ],
        "enumConstants": []
      },
      {
        "access": "public",
        "tag": "bean",
        "isAbstract": false,
        "name": "OrderService",
        "qualifiedName": "OrderService",
        "superTypes": [],
        "constructor": {
          "parameters": []
        },
        "fields": [],
        "methods": [
          {
            "access": "public",
            "isAbstract": false,
            "name": "placeOrder",
            "parameters": [
              {
                "name": "products",
                "type": {
                  "elementType": {
                    "qualifiedName": "Product",
                    "kind": "class"
                  },
                  "kind": "array"
                }
              }
            ],
            "returnType": {
              "qualifiedName": "Order",
              "kind": "class"
            }
          }
        ],
        "classes": [],
        "enumConstants": []
      }
    ]
  }
}
```


