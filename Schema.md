## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email  `         | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at  `    | datetime  | not null
`updated_at  `    | datetime  | not null
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `photos`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`title  `       | string    | not null
`image_url  `   | string    | not null
`author_id  `   | integer   | not null, indexed, foreign_key
`created_at  `  | datetime  | not null
`updated_at  `  | datetime  | not null
* `author_id` references `users`
* index on `author_id, unique: true`

## `follows`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`photos_id  `   | string    | not null, indexed, foreign_key
`author_id  `   | string    | not null, indexed, foreign_key
`created_at  `  | datetime  | not null
`updated_at  `  | datetime  | not null
* `author_id` references `users`
* `photo_id` references `photos`
* index on `[:author_id, :photo_id], unique: true`
* index on `:author_id, unique: true`
