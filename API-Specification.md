| Method | Url | Description | Sample Valid Request Body | Sample Valid Response Body | 
| ------ | --- | ---------- | --------------------------- | --------------------------- |
| GET   | `/api/products` | Return all products | - | [ListOfProductsResponse](wiki/Request-Response-Model#GetAllProductResponse)
| GET   | `/api/products?keyword={keyword}` | Search product by keyword | -  | [ListOfProductsResponse](wiki/Request-Response-Model#GetAllProductResponse)
| GET   | `/api/products/{id}` | Search product by productId |  - | ProductResponse
| POST   | `/api/cart/add-item` | Add item to cart |  AddItemRequest |
| GET   | `/api/cart/view-items` | View item in cart <br /> Ps. Required Headers: `user-id: {id}` <br />  (can use `{id}`=1) |  ViewCartRequest | ViewCartResponse