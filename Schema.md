# Postgresql Database Schema

## `users`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `username`        | string        | not null, unique, indexed |
| `email`           | string        | not null, unique, indexed |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, unique, indexed |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

 - indexed on `username, unique: true`
 - indexed on `email, unique: true`
 - indexed on `session_token, unique: true`
 - `has_one cart`
 - `has_many reviewed_products`

## `cart`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `product_id`    | bigint        | foreign key    |
| `user_id`         | bigint        | not null, foreign key |
| `created_at`      | datetime      | not null              |
| `updated_at`      | datetime      | not null              |

 - `belongs_to user`
 - `has_many products`

## `products`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`              | bigint        | not null, primary key |
| `price`           | decimal    | not null              |
| `description`    | text          | not null              |
| `bullet_desc` |text | not null, array, default |
| `name`            | string        | not null, indexed |
| `amount`          |int        | not null              |
| `created_at`      | datetime      | not null              |
| `updated_at`      | datetime      | not null              |

 - indexed on `name`
 - `bullet_desc` has default value of `[]`
 - `has_many reviews`
 - `has_many review_scores`
 - `has_one image`

## `reviews`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`             | bigint        | not null, primary key          |
| `body`            | text          | not null                       |
| `user_id`         | bigint        | not null, foreign key, indexed |
| `product_id`      | bigint        | not null, foreign key          |
| `score`          | int           | not null                       |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

 - indexed on `user_id`
 - `belongs_to product`
 - `belongs_to user`




