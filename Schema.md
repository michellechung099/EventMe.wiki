# Postgre Database Schema 

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`

## `events`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | bigint    | not null, primary key |
| `event_title`  | string    | not null              |
| `organizer_id` | integer   | foreign key           |
| `event_type`   | string    |                       |
| `category_id`  | integer   | foreign key           |
| `event_tags`   | string    |                       |
| `location`     | string    |                       |
| `date_time`    | datetime  | not null              |
| `recurring`    | boolean   | default: false        |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |


## `tickets`

| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | bigint    | not null, primary key          |
| `user_id`           | integer   | not null, indexed, foreign key |
| `order_number`      | integer   | not null                       |
| `order_date`        | date      | not null                       |
| `event_information` | text      | not null                       |
| `price`             | decimal   | not null                       |
| `quantity`          | integer   | not null                       |
| `event_id`          | integer   | not null, indexed, foreign key |


## `category` 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | bigint    | not null, primary key |
| `name`      | string    | not null              |


## `likes` 

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | bigint    | not null, primary key          |
| `user_id`   | integer   | not null, indexed, foreign key |
| `event_id`  | integer   | not null, indexed, foreign key |

