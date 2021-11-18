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
|`img_url`|string|not null |
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* index on `user_id`
* `album_id` references `users`
* index on `user_id`
* `album_id` doesn't necessarily need to be required because users can post photos without it being in an album. Users will have the option to add it to a album or not
* a photo belongs to a album

## `albums`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`title`|string|         |
|`description`|string|         |
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* `album_id` references `albums`
* index on `album_id`
* albums has_many `photos`

## `comments`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`photo_id`|integer|not null, indexed, foreign key|
|`body`|string|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* index on `author_id`
* `photo_id` references `photos`
* index on `img_id`

## `tags`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`name`|string|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* index on `user_id` 

## `photo_tags` joins table
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|integer|not null, primary key|
|`photo_id`|integer|not null, indexed, foreign key|
|`tag_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `photo_id` and `tag_id`
* `photo_id` references `photos`
* `tag_id` references `tags`

## `favorites`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`photo_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* `photo_id` references `photos`
* index on `[:user_id, :photo_id], unique: true` ~ this is because we do not want a user to be able to favorite the same photo twice.
