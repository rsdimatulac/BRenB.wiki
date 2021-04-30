[[/images/BRenB.png|Database Schema]]

# **Database Schema**

### `users`

| column name       | data type    | details                   |
|-------------------|--------------|---------------------------|
| `id`              | integer      | not null, primary key     |
| `firstName`       | string(50)   | not null                  |
| `lastName`        | string(50)   | not null                  |
| `email`           | string(50)   | not null, unique          |
| `username`        | string(30)   | not null, unique          |
| `hashedPassword`  | string binary   | not null               |
| `avatar`          | string(360)  |                           |
| `bio`             | text         |                           |
| `created_at`      | datetime     | not null                  |
| `updated_at`      | datetime     | not null                  |

- A `user` **hasMany** `listings`
- A `user` **hasMany** `reviews`
- A `user` **hasMany** `bookings`

### `listings`

| column name      | data type       | details                        |
|------------------|-----------------|--------------------------------|
| `id`             | integer         | not null, primary key          |
| `title`          | string(100)     | not null, unique               |
| `description`    | text            | not null                       |
| `type`           | string(20)      | not null                       |
| `host_id`        | integer         | not null, foreign key          |
| `price`          | float           | not null                       |
| `num_guests`     | integer         | not null                       |
| `num_beds`       | integer         | not null                       |
| `num_baths`      | integer         | not null                       |
| `city`           | string(30)      | not null                       |
| `state`          | string(30)      | not null                       |
| `latitude`       | float           | not null                       |
| `longitude`      | float           | not null                       |
| `rating`         | numeric(3, 2)   | not null                       |
| `created_at`     | datetime        | not null                       |
| `updated_at`     | datetime        | not null                       |

- `host_id` references `users(id)`
- A `listing` **belongsTo** a `user`
- A `listing` **hasMany** `reviews`
- A `listing` **hasMany** `bookings`
- A `listing` **hasMany** `images`

### `images`
| column name      | data type    | details                        |
|------------------|--------------|--------------------------------|
| `id`             | integer      | not null, primary key          |
| `listing_id`     | integer      | not null, foreign key          |
| `url`            | text         | not null                       |
| `created_at`     | datetime     | not null                       |
| `updated_at`     | datetime     | not null                       |

* `listing_id` references `listings(id)`
- An `image` **belongsTo** a `listing`

### `bookings`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, foreign key          |
| `listing_id`  | integer   | not null, foreign key          |
| `check_in`    | date      | not null                       |
| `check_out`   | date      | not null                       |
| `num_guests`  | integer   | not null                       |
| `total_cost`  | float     | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `listing_id` references `listings(id)`
* `user_id` references `users(id)`
- A `booking` **belongsTo** a `user`
- A `booking` **belongsTo** a `listing`

### `reviews`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `user_id`      | integer   | not null, foreign key          |
| `listing_id`   | integer   | not null, foreign key          |
| `review`       | text      | not null                       |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* `user_id` references `users(id)`
* `listing_id` references `listings(id)`
- A `review` **belongsTo** a `user`
- A `review` **belongsTo** a `listing`




