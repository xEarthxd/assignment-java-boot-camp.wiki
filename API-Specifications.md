## API Specifications

| Method | Url | Description | Sample Valid Request Body | Sample Valid Response Body | 
| ------ | --- | ---------- | --------------------------- | --------------------------- |
| GET   | `/api/products` | Return all products | - | [ListOfProductsResponse](#ListOfProductsResponse)
| GET   | `/api/products?keyword={keyword}` | Search product by keyword | -  | [ListOfProductsResponse](#ListOfProductsResponse)
| GET   | `/api/products/{id}` | Search product by productId |  - | [ProductResponse](#ProductResponse)
| POST   | `/api/cart/add-item` | Add item to cart |  [AddItemRequest](#AddItemRequest) |
| GET   | `/api/cart/view-items` | View item in cart <br /> Ps. Required Headers: `user-id: {id}` <br />  (can use `{id}`=1) | [ViewCartRequest](#ViewCartRequest) | [ViewCartResponse](#ViewCartResponse)
| GET   | `/api/cart/checkout` | Checkout cart <br /> Ps. Required Headers: `user-id: {id}` <br />  (can use `{id}`=1) | [CheckoutRequest](#CheckoutRequest) | [CheckoutResponse](#CheckoutResponse)
| GET   | `/api/order/view-items` | View order items <br /> Ps. Required Headers: <br /> - `user-id: {id}` (can use `id`=1) <br /> - `order-id: {id}` (get from `orderId` in `/api/cart/checkout` endpoint) | [ViewOrderRequest](#ViewOrderRequest) | [ViewOrderResponse](#ViewOrderResponse)
| POST   | `/api/order/pay` | Pay for order | [PayOrderRequest](#PayOrderRequest) | -
| GET   | `/api/order/summary` | View order items <br /> Ps. Required Headers: <br /> - `user-id: {id}` (can use `id`=1) <br /> - `order-id: {id}` (get from `orderId` in `/api/cart/checkout` endpoint) | [OrderSummaryRequest](#OrderSummaryRequest) | [OrderSummaryResponse](#OrderSummaryResponse)


## API Models

- ### ProductResponse
  ```
  {
      "id": 1,
      "name": "Fjallraven - Foldsack No. 1 Backpack, Fits 15 Laptops",
      "price": 109.95,
      "description": "Your perfect pack for everyday use and walks in the forest. Stash your laptop (up to 15 inches) in the padded sleeve, your everyday"
  }
  ```
---
- ### ListOfProductsResponse
  ```
  [
      {
        "id": 1,
        "name": "Fjallraven - Foldsack No. 1 Backpack, Fits 15 Laptops",
        "price": 109.95,
        "description": "Your perfect pack for everyday use and walks in the forest. Stash your laptop (up to 15 inches) in the padded sleeve, your everyday"
        },
      {
        "id": 2,
        "name": "Mens Casual Premium Slim Fit T-Shirts ",
        "price": 22.3,
        "description": "Slim-fitting style, contrast raglan long sleeve, three-button henley placket, light weight & soft fabric for breathable and comfortable wearing. And Solid stitched shirts with round neck made for durability and a great fit for casual fashion wear and diehard baseball fans. The Henley style round neckline includes a three-button placket."
      },
      {
        "id": 3,
        "name": "Mens Cotton Jacket",
        "price": 55.99,
        "description": "great outerwear jackets for Spring/Autumn/Winter, suitable for many occasions, such as working, hiking, camping, mountain/rock climbing, cycling, traveling or other outdoors. Good gift choice for you or your family member. A warm hearted love to Father, husband or son in this thanksgiving or Christmas Day."
      },
      {
        "id": 4,
        "name": "Mens Casual Slim Fit",
        "price": 15.99,
        "description": "The color could be slightly different between on the screen and in practice. / Please note that body builds vary by person, therefore, detailed size information should be reviewed below on the product description."
      }
  ]
  ```
---
- ### AddItemRequest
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
---
- ### ViewCartRequest
  - Request Headers:
    - `Content-Type: application/json`
    - `user-id: 1`

- ### ViewCartResponse
  - Response body:
  ```
  {
      "userId": 1,
      "cartId": 1,
      "count": 1,
      "items": [
          {
              "productId": 2,
              "name": "Mens Casual Premium Slim Fit T-Shirts ",
              "price": 22.3,
              "description": "Slim-fitting style, light weight & soft fabric for breathable and comfortable wearing. And Solid stitched shirts with round neck made for durability and a great fit for casual fashion wear and diehard baseball fans."
          }
      ]
  }
  ```
---
- ### CheckoutRequest
  - Request Headers:
    - `user-id: 1`

- ### CheckoutResponse
  ```
  {
      "userId": 1,
      "orderId": 1,
      "message": "Successfully checked out"
  }
  ```
---
- ### ViewOrderRequest
  - Request Headers:
    - `user-id: 1`
    - `order-id: 1` -> get from `orderId` in `/api/cart/checkout` endpoint

- ### ViewOrderResponse
  ```
  {
      "userId": 1,
      "orderId": 1,
      "orderStatus": "IN_PROGRESS",
      "count": 2,
      "items": [
          {
              "productId": 1,
              "name": "Fjallraven - Foldsack No. 1 Backpack, Fits 15 Laptops",
              "price": 109.95,
              "description": "Your perfect pack for everyday use and walks in the forest. Stash your laptop (up to 15 inches) in the padded sleeve, your everyday"
          },
          {
              "productId": 3,
              "name": "Mens Cotton Jacket",
              "price": 55.99,
              "description": "great outerwear jackets for Spring/Autumn/Winter, suitable for many occasions, such as working, hiking, camping, mountain/rock climbing, cycling, traveling or other outdoors."
          }
      ],
      "amount": 165.94
  }
  ```
---
- ### PayOrderRequest
  ```
  {	
  	"userId": 1,	
  	"orderId": 1,	
  	"paymentChannel": "CARD",
  	"cardInfo": {
  		"cardName": "John Doe",
  		"cardNo": "5105105105105100",
  		"cvv": "849",
  		"exp": "23/10"
  	},
  	"amount": 165.94 // Get from ViewOrderResponse
  }
  ```
---
- ### OrderSummaryRequest
  - Request Headers:
    - `user-id: 1`
    - `order-id: 1`

- ### OrderSummaryResponse
  ```
  {
    "invoiceNo": "INV-001",
    "name": "John Mayer",
    "shippingAddress": "142/34-5  Bang Phueng, Pra Pradaeng, Samutprakarn, Thailand 10130",
    "transactionDate": "2022-03-03 17:04:32.592",
    "amount": 165.94,
    "count": 2,
    "items": [
        {
            "productId": 1,
            "name": "Fjallraven - Foldsack No. 1 Backpack, Fits 15 Laptops",
            "price": 109.95,
            "description": "Your perfect pack for everyday use and walks in the forest. Stash your laptop (up to 15 inches) in the padded sleeve, your everyday"
        },
        {
            "productId": 3,
            "name": "Mens Cotton Jacket",
            "price": 55.99,
            "description": "great outerwear jackets for Spring/Autumn/Winter, suitable for many occasions, such as working, hiking, camping, mountain/rock climbing, cycling, traveling or other outdoors."
        }
    ]
  }
  ```