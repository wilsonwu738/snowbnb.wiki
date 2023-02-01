# Postgres Database Schema


## `users`

| column name       |data type  | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique, true`
* `has_many_listings`
* `has_many_reservations`
* `has_many_reviews`


## `listings`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | bigint    | not null, primary              |
| `descriptions` | text      | not null                       |
| `location`     | string    | not null                       |
| `owner_id`     | bigint    | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* index on `owner_id`
* `owner_id` references `users`
* `belongs_to owner`


## `reservations`

| column name   | data type  | details                        |
|---------------|------------|--------------------------------|
| `id`          | bigint     | not null, primary key          |
| `created_at`  | datetime   | not null                       |
| `updated_at`  | datetime   | not null                       |
| `reservee_id` | bigint     | not null, indexed, foreign key |

* index on `reservee_id`
* `reservee_id` references `users`
* `belongs_to reservee`


## `reviews`

| column name   | data type  | details                        |
|---------------|------------|--------------------------------|
| `id`          | bigint     | not null, primary key          |
| `created_at`  | datetime   | not null                       |
| `updated_at`  | datetime   | not null                       |
| `reviewer_id` | bigint     | not null, indexed, foreign key |

* index on `reviewer_id`
* `reviewer_id` references `users`
* `belongs_to reviewer`
