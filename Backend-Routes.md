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
* `POST /api/photos` - creates a image
* `DELETE /api/photos/:id` - delete an image

### `albums`
* `GET /api/albums` - returns index of all albums (filtered by `data/params`)
* `GET /api/albums/:id` - returns specific albums
* `POST /api/albums` - creates a albums
* `DELETE /api/albums/:id` - delete an albums