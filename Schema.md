# Postgres Database Schema
## `users`
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `age`             | integer   | not null                  |
| `username`        | string    | not null, indexed, unique |
| `session_token`   | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `name`            | string    | indexed                   |
| `about`           | text      |                           |
| `pronouns`        | string    |                           |
| `website`         | string    |                           |
| `created_at`      | datetime  | not null                  |
| `update_at`       | datetime  | not null                  |
* index on `email email, unique: true`
* index on `username, unique: true`
* index on `session_token, unique: true`
* index on `name`
* `has_many pins`
* `has_many boards`
* `has_many followers`
* `has_many followings`

## `pins`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `details`     | text      |                                |
| `user_id`     | integer   | not null, indexed, foreign key |
| `board_id`    | integer   | indexed, foreign key           |
| `created_at`  | datetime  | not null                       |
| `update_at`   | datetime  | not null                       |
* index on `user_id`
* index on `board_id`
* `belongs_to user`
* `belongs_to board`

## `boards`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null                       |
| `details`     | text      |                                |
| `public`      | boolean   | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `pin_id`      | integer   | indexed, foreign key           |
| `created_at`  | datetime  | not null                       |
| `update_at`   | datetime  | not null                       |
* index on `user_id`
* index on `pin_id`
* `has_many pins`
* `belongs_to user`

## `follows`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key        |
| `follower_id` | string    | indexed, foreign key         |
| `following_id`| string    | indexed, foreign key         |
| `created_at`  | datetime  | not null                     |
| `update_at`   | datetime  | not null                     |
* index on `follower_id`
* index on `following_id`
* `belongs_to user`


