# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `phone`           | string    | not null, indexed, unique |
| `fname`           | string    | not null                  |
| `lname`           | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `phone, unique: true`
+ index on `session_token, unique: true`
+ `has_many reservations`
+ `has_many reviews`
+ `has_many bars_booked through reservations`
  
## `bars`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `name`               | string    | not null                       |
| `address`            | string    | not null                       |
| `description`        | text      |                                |
| `type`               | string    |                                |
| `price`              | string    | not null                       |
| `capacity`           | integer   | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ has many `reservations`
+ has many `booked_guests` through `reservations`
  
## `reservations`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `bar_id`          | bigint    | not null, indexed, foreign key |
| `num_guests`      | integer   | not null                       |
| `date`.           | date      | not null                       |
| `time`            | time      | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `bar_id` references `bars`
+ index on `[:bar_id, :user_id], unique: false`
+ `belongs_to bar`
+ `belongs_to user`

## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `author_id`       | bigint    | not null, indexed, foreign key |
| `bar_id`          | bigint    | not null, indexed, foreign key |  
| `rating`          | integer   | not null                       |
| `body`            | text      | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users`  
+ `bar_id` references `bars`
+ index on `[:bar_id, :author_id]`
+ `belongs_to bar`
+ `belongs_to user`

## `tags`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `bar_id`             | bigint    | not null, indexed, foreign_key |
| `descriptor`         | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ index on `:bar_id`