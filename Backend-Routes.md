## HTML
`GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns the information for a specific user
* `POST /api/users` - signs up a user and log-in the user

### `session`
* `POST /api/session` - signs in 
* `DELETE /api/session` - signs out

### `listings`
* `GET /api/listings` - returns all listings
* `GET /api/listings/:id` - returns a specific listing
* `POST /api/listings` - creates a new listing
* `PATCH /api/listings/:id` - updates a listing
* `DELETE /api/listings/:id` - delete a listing 

### `reservations`
* `GET /api/reservations` - returns all reservations
* `GET /api/reservations/:id` - returns a specific reservation
* `POST /api/reservations` - creates a new reservations
* `PATCH /api/reservations/:id` - updates a reservation
* `DELETE /api/reservations/:id` - delete a reservation

### `reviews`
* `POST /api/reviews` - creates a new review
* `PATCH /api/reviews/:id` - updates a review
* `DELETE /api/reviews/:id` - delete a review