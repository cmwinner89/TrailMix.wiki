## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `fname`           | string    | not null                  |
| `lname`           | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null indexed, unique  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token,  unique: true`

## `trails`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id `            | integer   | not null, primary key          |
| `trail_name`     | string    | not null, indexed              |
| `summary`        | text      | not null                       |
| `description`    | text      |                                |
| `length`         | integer   | not null                       |
| `elevation_gain` | integer   | not null                       |
| `latitude`        | integer   | not null                      |
| `longitude`       | integer   | not null                      |
| `route_type`     | string    | not null                       |
| `difficulty`     | string    | not null                       |
| `park_id`        | integer   | not null, indexed, foreign key |
| `create_at`      | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

* index on `trail_name`
* `park_id` references `parks`
* `route_type` include loop, out-and0back, point-to-point

## `parks`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `park_name`   | string    | not null, indexed     |
| `description` | text      | not null              |
| `contact`     | string    | not null              |
| `acreage`     | integer   | not null              |
| `park_type`   | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* index on `park_name`
* `park-type` include state, national, recreational

## `reviews`
| column name | data type | details           |
|-------------|-----------|-------------------|
| `id`          | integer   | not null          |
| `post_date`   | date      | not null          |
| `rating`      | integer   | not null          |
| `review`      | text      | not null          |
| `user_id`     | integer   | not null, indexed |
| `trail_id`    | integer   | not null, indexed |
| `created_at`  | datetime  | not null          |
| `updated_at`  | datetime  | not null          |
* `user_id` references `users`
* `trail_id` references `trails`

## `photos`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `post_date`   | date      | not null                       |
| `caption`     | string    |                                |
| `user_id`     | integer   | not null, indexed, foreign key |
| `trail_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id` references `users`
* `trail_id` reference `trails`