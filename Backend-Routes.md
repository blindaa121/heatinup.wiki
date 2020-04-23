# Backend Routes 

## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - sign up 
### `session`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out 
### `sneakers`
* `GET /api/sneakers` - returns relevant sneakers (filtered by `data`/`params`)
* `GET /api/sneakers/:id` - returns a particular sneaker
### `listings`
* `GET /api/sneakers/:id/listings` - returns all listings for the current sneaker
* `GET /api/sneakers/:id/listings/:listing_id` returns individual listing for the current sneaker
### `shopping_cart`
* `GET /api/user/:id/cart` - returns all listings in the user's cart 
* `POST /api/user/:id/cart` - adds a listing to the user's cart 
* `DELETE /api/user/:id/cart/:listing_id` - removes a listing from the user's cart

 
