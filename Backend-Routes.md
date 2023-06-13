# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the current user's information of reservations made and reviews left
+ `POST /api/users` - sign up

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `bars`
+ `GET /api/bars` - returns relevant bars (filtered by `data`/`params`)
+ `GET /api/bars/:id` - returns bar
+ `POST /api/bars` - creates a bar
+ `PATCH /api/bars/:id` - edit a bar's information
+ `DELETE /api/bars/:id` - remove a bar

### `reservations`
+ `GET /api/reservations` - returns relevant reservations (filtered by `data`/`params`)
+ `GET /api/reservations/:id` - returns reservation
+ `POST /api/reservations` - creates a reservation
+ `PATCH /api/reservations/:id` - edit a reservation
+ `DELETE /api/reservations/:id` - remove a reservation

### `reviews`
+ `POST /api/bars/reviews` - create a review
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - delete a review