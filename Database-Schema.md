# Database Schema

## `users`

| column name     | datatype | details                     |
|-----------------|----------|-----------------------------|
| `id`             | integer  | not null, primary key       |
| `email`           | string   | not null, unique, indexed   |
| `password_digest` | string   | not null                    |
| `session_token`   | string   | not null, unique, indexed   |
| `name`           | string   | not null                    |
| `image_url`       | string   | |
| `created_at`      | datetime | not null                    |
| `updated_at`      | datetime | not null                    |


## `friends`

| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| `id`          | integer  | not null, primary key          |
| `user_id`     | integer  | not null, indexed, foreign key |
| `friend_id`   | integer  | not null, indexed, foreign key |

* Will add index to `user_id`/`friend_id` combo (compound index) and check for uniqueness
* `user_id` refers to `users` table
* `friend_id` refers to `users` table

## `bills`
As a starting point, will only allow one user to be the original payer of the bill. A stretch feature will be multiple payers. I'm guessing receipt image might be a stretch feature.

| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| `id`          | integer  | not null, primary key          |
| `creator_id`  | integer  | not null, indexed, foreign key |
| `description` | string   | not null                       |
| `image`      | string   |                                |
| `note`        | string   |                                |
| `payer_id` | integer | not null, indexed, foreign key |
| `amount` | decimal | not null |

* `creator_id` refers to `users` table
* `payer_id` refers to `users` table

## `user_bill_shares`
Amount a user owes for a bill.

| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| `id`          | integer  | not null, primary key          |
| `user_id`     | integer  | not null, indexed, foreign key |
| `bill_id`     | integer  | not null, indexed, foreign key |
| `amount`      | decimal    | not null                       |

* Will add index to `user_id`/`bill_id` combo (compound index) and check for uniqueness
* `user_id` refers to `users` table
* `bill_id` refers to `bills` table

## `comments`

| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| `id`          | integer  | not null, primary key          |
| `creator_id`  | integer  | not null, indexed, foreign key |
| `body`        | string   | not null                       |
| `created_at`  | datetime | not null                       |
| `bill_id` | integer | not null, foreign key, indexed |

* `creator_id` refers to `users` table
* `bill_id` refers to `bills` table

## `payments`
Is this fake checkout? If so, it's a stretch feature.

| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| `id`          | integer  | not null, primary key          |
| `payer_id`    | integer  | not null, indexed, foreign key |
| `receiver_id` | integer  | not null, indexed, foreign key |
| `amount`      | decimal    | not null                       |

* `payer_id` refers to `users` table
* `receiver_id` refers to `users` table