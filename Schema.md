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
|`poster_id`|integer|not null, indexed, foreign key|
|`image`|**not sure about data type... (string? for img_url??)** |not null |
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `poster_id` references `users`
* index on `user_id`

## `album`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`album_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `album_id` references `album`
* index on `album_id`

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
|`body`|string|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

*`author_id` references `users`
*index on `author_id`

