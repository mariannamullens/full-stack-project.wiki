# Database Schema

## `users`
Question before I begin: should image URL be a stretch goal, and will I have to host it somewhere else?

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

Add index to user_id/friend_id combo (compound index!)

## `bills`
As a starting point, will only allow one user to be the original payer of the bill. A stretch feature will be multiple payers. I'm guessing receipt image might be a stretch feature.

| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key          |
| creator_id  | integer  | not null, indexed, foreign key |
| description | string   | not null                       |
| image       | string   |                                |
| note        | string   |                                |
| payer_id | integer | not null, indexed, foreign key |
| amount | decimal | not null |

## `user_bill_shares`
Amount a user owes for a bill.

| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key          |
| user_id     | integer  | not null, indexed, foreign key |
| bill_id     | integer  | not null, indexed, foreign key |
| amount      | decimal    | not null                       |

## `payments`
Is this fake checkout? If so, it's a stretch feature.

| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key          |
| payer_id    | integer  | not null, indexed, foreign key |
| receiver_id | integer  | not null, indexed, foreign key |
| amount      | decimal    | not null                       |

## `comments`

| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key          |
| creator_id  | integer  | not null, indexed, foreign key |
| body        | string   | not null                       |
| created_at  | datetime | not null                       |
| bill_id | integer | not null, foreign key, indexed |