# Postgres Database Schema

## `users`

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `username`        | string    | not null, indexed, unique      |
| `email`           | string    | not null, indexed, unique      |
| `password_digest` | string    | not null                       |
| `session_token`   | string    | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many :listings`
- `has_many :reservations`
- `has_many :reviews`

## `listings`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`            | bigint    | not null, primary key          |
| `title`         | string    | not null                       |
| `description`   | text      | not null                       |
| `price`         | decimal   | not null                       |
| `wifi`          | boolean   | default: false                 |
| `pet_friendly`  | boolean   | default: false                 |
| `air_conditioning`| boolean | default: false                 |
| `heating`       | boolean   | default: false                 |
| `amenities`     | text      |                                |
| `latitude`      | decimal   |                                |
| `longitude`     | decimal   |                                |
| `address`       | string    |                                |
| `host_id`       | bigint    | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

- `host_id` references `users`
- index on `host_id`
- `belongs_to :host`
- `has_many :reservations`
- `has_many :reviews`

## `reservations`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`            | bigint    | not null, primary key          |
| `user_id`       | bigint    | not null, indexed, foreign key |
| `listing_id`    | bigint    | not null, indexed, foreign key |
| `start_date`    | date      | not null                       |
| `end_date`      | date      | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

- `user_id` references `users`
- `listing_id` references `listings`
- index on `user_id`
- index on `listing_id`
- index on `[:user_id, :listing_id], unique: true`
- `belongs_to :user`
- `belongs_to :listing`

## `reviews`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`            | bigint    | not null, primary key          |
| `user_id`       | bigint    | not null, indexed, foreign key |
| `listing_id`    | bigint    | not null, indexed, foreign key |
| `rating`        | integer   | not null                       |
| `comment`       | text      |                                |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

- `user_id` references `users`
- `listing_id` references `listings`
- index on `user_id`
- index on `listing_id`
- index on `[:user_id, :listing_id], unique: true`
- `belongs_to :user`
- `belongs_to :listing`