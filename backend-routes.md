## Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed phoyo and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `photos`
+ `GET /api/photos` - returns relevant photos (filtered by `data`/`params`)
+ `GET /api/photos/:id` - returns photo
+ `POST /api/photos` - creates a photo
+ `PATCH /api/photos/:id` - edit a photo
+ `DELETE /api/photos/:id` - remove a photo
