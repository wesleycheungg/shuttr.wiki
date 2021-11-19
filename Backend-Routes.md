# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns the user information of displayed photos
* `GET /api/users/id` - returns individual user
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `photos`
* `GET /api/photos` - returns relevant photos (filtered by `data/params`)
* `GET /api/photos/:id` - returns specific image
* `POST /api/photos` - create a image
* `DELETE /api/photos/:id` - delete a image

### `albums`
* `GET /api/users/:user_id/albums` - returns specific users albums
* `GET /api/albums/:id` - returns specific album
* `POST /api/albums` - creates a album
* `DELETE /api/albums/:id` - delete a album


### `comments`
* `POST /api/comments` - creates a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment

### `tags`
* `POST /api/tags` - creates a tag
* `DELETE /api/tags/:id` - delete a tag

