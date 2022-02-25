# Backend Routes
## HTML
* `GET/` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:user_id` - returns the user's profile including user's info, following info, pins and boards
* `POST /api/users` - sign up a new user
* `PATCH /api/users/:user_id` - edit the user's profile info

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `pins`
* `GET /api/pins/:id` - returns specific pin
* `POST /api/pins` - create a new pin
* `PATCH /api/pins/:id` - edit a pin
* `DELETE /api/pins/:id` - delete a pin

### `boards`
* `GET /api/boards/:id` - returns specific board displaying pins belong to it
* `POST /api/boards` - create a new board
* `PATCH /api/boards/:id` - edit a board
* `DELETE /api/boards/:id` - delete a board



