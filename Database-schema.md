## `users`
| id              | integer  | not null, primary key     |
|-----------------|----------|---------------------------|
| fname           | string   | not null                  |
| lname           | string   | not null                  |
| email           | string   | not null, indexed, unique |
| city            | string   |                           |
| state           | string   |                           |
| password_digest | string   | not null                  |
| session_token   | string   | not null, indexed, unique |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |
* index on `email, unique: true`
* index on `session_token,  unique: true`

## `trails`
| id             | integer  | not null, primary key          |
|----------------|----------|--------------------------------|
| trail_name     | string   | not null, indexed              |
| summary        | text     | not null                       |
| description    | text     | not null                       |
| length         | integer  | not null                       |
| elevation_gain | integer  | not null                       |
| route_type     | string   | not null                       |
| difficulty     | string   | not null                       |
| park_id        | integer  | not null, indexed, foreign key |
| created_at     | datetime | not null                       |
| updated_at     | datetime | not null                       |

* index on `trail_name`
* `park_id` references `parks`