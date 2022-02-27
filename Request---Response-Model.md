### ProductResponse
```
{
    "id": Integer,
    "name": String,
    "price": Float,
    "description": String
}
```

### ListOfProductsResponse
```
[
  {
    "id": Integer,
    "name": String,
    "price": Float,
    "description": String
  },

  ...

  {
     "id": Integer,
     "name": String,
     "price": Float,
     "description": String
   },
]
```

### AddItemRequest
- Request Headers:
  - `Content-Type: application/json`
- Request body:
  ```
  {	
      "userId": 1,	
      "productId": 2,	
      "quantity": 1
  }
  ```
### ViewCartRequest
- Request Headers:
  - `Content-Type: application/json`
  - `user-id: {id}`

### ViewCartResponse
- Response body:
```
{
    "userId": Integer,
    "cartId": Integer,
    "count": Integer,
    "items": [
        {
            "productId": Integer,
            "name": String,
            "price": Float,
            "description": String
        },
        ...
        {
            "productId": Integer,
            "name": String,
            "price": Float,
            "description": String
        }
    ]
}
```
