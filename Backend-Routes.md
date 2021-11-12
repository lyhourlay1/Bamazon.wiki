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

### `cart`
+ `POST /api/carts` - add a product to the user's cart
+ `DELETE /api/carts/:id` - remove the product from the user's cart

Note: cart does not include a `GET` route because we will have these routes render the `api/carts/show.json.jbuilder` view. See [Sample State](sample-state). 