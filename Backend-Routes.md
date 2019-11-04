## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `Users`
* `POST /api/users` - sign up
### `Session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out
### `Restaurants`
* `GET /api/cities/:city_id/restaurants` - restaurants index, nested under city
* `GET /api/cities/:city_id/restaurants/:restaurant_name` - restaurant show page, nested under city
### `Reservations`
* `GET /api/users/:user_id/reservations` - reservations index, nested under user
* `POST /api/reservations` - create new reservation, session: user_id, form body: restaurant_id
* `PATCH /api/users/:user_id/reservations/:reservation_id` - update reservation, form body: user_id, restaurant_id
* `DELETE /api/users/:user_id/reservations/:reservation_id` - cancel reservation, form body: user_id, restaurant_id
### `Reviews`
* `GET /api/users/:user_id/reviews` - reviews index, nested under user page
* `GET /api/restaurants/:restaurant_id/reviews` - reviews index, nested under restaurant page
* `POST /api/restaurants/:restaurant_id/reviews` - create review on restaurant show page
### `Cuisine Types`
* `GET /api/cuisine_types`
### `Pricings`
* `GET /api/pricings`