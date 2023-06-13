# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the current user's information of reservations made and reviews left
+ `POST /api/users` - sign up
+ `PATCH /api/users/:id` - edit an existing user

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
+ `POST /api/reviews` - create a review
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - delete a review

### `tags`
+ `GET /api/tags` - returns relevant tags (filtered by `data`/`params`)
+ `GET /api/tags/:id` - returns tag
+ `POST /api/tags` - create a tag
+ `PATCH /api/tags/:id` - edit a tag
+ `DELETE /api/tags/:id` - delete a tag