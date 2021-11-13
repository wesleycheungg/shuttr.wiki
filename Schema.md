# Postgres Database Schema

## `users`

|**column name**|**data type**|**details**|
|---|---|---|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session, unique: true`

## `photos`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`album_id`|integer|indexed, foregin key|
|`image_url`|string|not null |
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* index on `user_id`
* `album_id` references `users`
* index on `user_id`
* `album_id` doesn't necessarily need to be required because users can post photos without it being in an album. Users will have the option to add it to a album or not
* photo's belong to a album

## `albums`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`album_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id references `user`s
* `album_id` references `albums`
* index on `album_id`
* albums has_many photos

## `favorites`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`img_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* `img_id` references `photos`

## `comments`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|integer|not null, primary key|
|`author_id`|integer|not null, indexed, foreign key|
|`img_id`|integer|not null, indexed, foregin key|
|`body`|string|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `author_id` references `users`
* index on `author_id`
* `img_id` references photos
* index on `img_id`

