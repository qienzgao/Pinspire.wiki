# Postgres Database Schema
## users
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
