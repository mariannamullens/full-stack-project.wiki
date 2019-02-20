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
| user_id     | integer  | not null, indexed, foreign key |
| friend_id   | integer  | not null, indexed, foreign key |

## `bills`

| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key          |
| creator_id  | integer  | not null, indexed, foreign key |
| description | string   | not null                       |
| amount      | float    | not null                       |
| image       | string   |                                |
| note        | string   |                                |
| created_at  | datetime | not null                       |

## `user_bills`
A join table, but not just a join table: this is where you can assign users to a bill and say what amount they are responsible for. I'm guessing the calculations will occur somewhere else, and we'll want to store the total amount they owe for a particular bill_id to this table.

| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key          |
| user_id     | integer  | not null, indexed, foreign key |
| bill_id     | integer  | not null, indexed, foreign key |
| amount      | float    | not null                       |

## `payments`
Because payments are independent of individual bills (as far as I can tell), I'm guessing payments should live in a separate table.

| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key          |
| payer_id    | integer  | not null, indexed, foreign key |
| receiver_id | integer  | not null, indexed, foreign key |
| amount      | float    | not null                       |

## `comments`

| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key          |
| creator_id  | integer  | not null, indexed, foreign key |
| body        | string   | not null                       |
| created_at  | datetime | not null                       |