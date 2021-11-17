# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns the user information of displayed photos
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
* `GET /api/albums` - returns index of all albums (filtered by `data/params`)
* `GET /api/albums/:id` - returns specific album
* `POST /api/albums` - creates a album
* `DELETE /api/albums/:id` - delete a album

### `comments`
* `GET /api/comments/:id` - returns comment
* `POST /api/comments` - creates a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment

### `tags`
* `GET /api/tags/:id` - returns tag
* `POST /api/tags` - creates a tag
* `PATCH /api/tags/:id` - edit a tag
* `DELETE /api/tags/:id` - delete a tag

