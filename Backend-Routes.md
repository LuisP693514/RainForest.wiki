## HTML

 - `GET /` - `StaticPagesController#root`

## Api Endpoints

 `Users`
  - `POST /api/users` - sign up

 `products`
  - `GET /api/products` - used for search
  - `GET /api/products/:id` - grab a single product
  
 `session`
  - `GET /api/session` - restore session
  - `POST /api/session` - log in
  - `DELETE /api/session` - log out

 `cart`
  - `GET /api/cart` - list the cart items
  - `POST /api/cart` - add item 
  - `DELETE /api/cart` - remove item

 `reviews`
  - `GET /api/products/:product_id/reviews` - grab the reviews of a specific product
  - `POST /api/products/:product_id/reviews` - creating review