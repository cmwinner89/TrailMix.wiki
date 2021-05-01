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