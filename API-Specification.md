| Method | Url | Description | Sample Valid Request Body | Sample Valid Response Body | 
| ------ | --- | ---------- | --------------------------- | --------------------------- |
| GET   | `/api/products` | Return all products | - | [ListOfProductsResponse](#ListOfProductsResponse)
| GET   | `/api/products?keyword={keyword}` | Search product by keyword | -  | [ListOfProductsResponse](#ListOfProductsResponse)
| GET   | `/api/products/{id}` | Search product by productId |  - | [ProductResponse](#ProductResponse)
| POST   | `/api/cart/add-item` | Add item to cart |  [AddItemRequest](#AddItemRequest) |
| GET   | `/api/cart/view-items` | View item in cart <br /> Ps. Required Headers: `user-id: {id}` <br />  (can use `{id}`=1) | [ViewCartRequest](#ViewCartRequest) | [ViewCartResponse](#ViewCartResponse)




## ProductResponse
```
{
    "id": Integer,
    "name": String,
    "price": Float,
    "description": String
}
```

## ListOfProductsResponse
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

## AddItemRequest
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

## ViewCartRequest
- Request Headers:
  - `Content-Type: application/json`
  - `user-id: {id}`

## ViewCartResponse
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
