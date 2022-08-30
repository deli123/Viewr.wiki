## Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns all users
+ `GET /api/users/:id` - returns user with specified id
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

### `albums`
+ `GET /api/albums` - returns relevant albums (filtered by `data`/`params`)
+ `GET /api/albums/:id` - returns album
+ `POST /api/albums` - creates an album
+ `PATCH /api/albums/:id` - edit an album
+ `DELETE /api/albums/:id` - remove an album

### `comments`
+ `GET /api/comments` - returns relevant comments (filtered by `data`/`params`)
+ `GET /api/comments/:id` - returns a comment
+ `POST /api/comments` - creates a comment
+ `PATCH /api/comments/:id` - edit a comment
+ `DELETE /api/comments/:id` - remove a comment

### `tags`
+ `GET /api/tags` - returns relevant comments (filtered by `data`/`params`)
+ `GET /api/tags/:id` - returns tag
+ `POST /api/tags/` - creates a tag
+ `PATCH /api/tags/:id` - edit a tag
+ `DELETE /api/tags/:id` - remove a tag