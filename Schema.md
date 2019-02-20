# Database Schema

## `users`

| column name     | datatype | details                     |
|-----------------|----------|-----------------------------|
| id              | integer  | not null, primary key       |
| email           | string   | not null, unique, indexed   |
| password_digest | string   | not null                    |
| session_token   | string   | not null, unique, indexed   |
| name            | string   | not null                    |
| image_url       | string   | not null, will have default |
| created_at      | datetime | not null                    |
| updated_at      | datetime | not null                    |

## `friends`

| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key          |
| user_id     | string   | not null, indexed, foreign key |
| friend_id   | string   | not null, indexed, foreign key |