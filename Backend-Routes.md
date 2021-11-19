# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `products`
+ `GET /api/products` - returns relevant products (filtered by `tag`/`keyword`)
+ `GET /api/products/:id` - returns the product
+ `POST /api/products` - creates a product 
+ `PATCH /api/products/:id` - edit the product info
+ `DELETE /api/products/:id` - remove the product from site

### `orders`
+ `GET /api/orders` - returns all orders 
+ `GET /api/orders/:id` - returns a specific order
+ `POST /api/orders ` - creates a order 
+ `PATCH /api/orders/:id` - edit the order info
+ `DELETE /api/orders/:id` - remove the order from site

### `carts`
+ `POST /api/carts` - create a cart
+ `DELETE /api/carts/:id` - remove the cart
+ `PATCH /api/carts/:id` - edit the order in the cart

### `reviews`
+ `GET /api/reviews` - returns all reviews 
+ `GET /api/reviews/:id` - returns a specific review 
+ `POST /api/reviews ` - creates a review 
+ `PATCH /api/reviews/:id` - edit the edit info
+ `DELETE /api/reviews/:id` - remove the review from site

### `transactions`
+ `GET /api/transactions ` - returns all transactions 
+ `GET /api/transactions/:id` - returns a specific transaction
+ `POST /api/transactions ` - creates a transaction 
 
Note: cart does not include a `GET` route because we will have these routes render the `api/carts/show.json.jbuilder` view. See [Sample State](sample-state). transactions cannot be edited or deleted.