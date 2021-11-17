# Postgres Database Schema
## Users
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ has_many `reviews`
+ each user/session has_one `cart`
+ has_many `transactions`
+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
## Products
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `product_name`       | string    | not null                       |
| `description`        | string    | not null                       |
| `price`              | integer   | not null                       |
| `quantity`           | integer   | not null                       |
| `seller_name`        | string    | not null, indexed, unique      |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ belongs_to `cart`
+ belongs_to `transaction`
+ index on `seller_id, unique: true`
+ `id` references `product_id`
+ `seller_name` references `Company who sells the product`  
+ `quantity` references `available number of the product`  

## Reviews
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `product_id`         | integer   | not null                       |
| `score`              | integer   | not null                       |
| `body`               | string    | not null                       |
| `user_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ belongs_to `users`
+ `user_id` references `users`  
+ `product_id` references `products`
## Orders 
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `product_id`         | integer   | not null, indexed, foreign key |
| `product_name`       | string    | not null                       |
| `price`              | integer   | not null                       |
| `quantity`           | integer   | not null                       |
| `user_id`            | string    | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ belongs_to `carts`
+ has_many `products`
+ index on `user_id`
+ index on `product_id`
## Carts 
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `order_id`           | integer   | not null, indexed, foreign key |
| `user_id`            | integer   | not null, indexed, foreign key |

+ has_many `order`
+ belongs_to `user`

## Transactions 
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `product_id`         | integer   | not null, indexed, foreign key |
| `product_name`       | string    | not null                       |
| `price`              | integer   | not null                       |
| `quantity`           | integer   | not null                       |
| `user_id`            | string    | not null, indexed, foreign key |
| `status`             | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ belongs_to `user`
+ has_many `products`
+ index on `user_id`
+ index on `product_id`
