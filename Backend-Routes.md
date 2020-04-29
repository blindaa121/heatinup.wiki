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
* `GET /api/sneakers/:sneaker_id/listings` - returns all listings for the current sneaker
* `GET /api/sneakers/:sneaker_id/listings/:id` - returns individual listing for the current sneaker
* `POST /api/sneakers/:sneaker_id/listings/` - create a new listing
* `PATCH /api/sneakers/:sneaker_id/listings/:id` - edit a current listing 
* `DELETE /api/sneakers/:sneaker_id/listings/:id` - remove a listing
### `shopping_cart`
* `GET /api/user/:user_id/cart` - returns all listings in the user's cart 
* `POST /api/user/:user_id/cart` - adds a listing to the user's cart 
* `DELETE /api/user/:user_id/cart/:id` - removes a listing from the user's cart

 
