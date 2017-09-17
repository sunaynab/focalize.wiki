## `users`

| Column Name        | data type  | details                   |
|:------------------:|:----------:|:-------------------------:|
| `id`               | integer    | not null, primary key     |
| `username`         | string     | not null, indexed         |
| `email`            | string     | not null, indexed, unique |
| `img_url`          | string     | not null                  |
| `password_digest`  | string     | not null                  |
| `session_token`    | string     | not null, indexed, unique |
| `created_at`       | datetime   | not null                  |
| `updated_at`       | datetime   | not null                  |

## `photos`

| Column Name        | data type  | details                               |
|:------------------:|:----------:|:-------------------------------------:|
| `id`               | integer    | not null, primary key                 |
| `image_url`        | string     | not null, indexed                     |
| `user_id`          | integer    | not null, indexed, foreign key        | 
| `created_at`       | datetime   | not null                              |
| `updated_at`       | datetime   | not null                              |

* `user_id` references `users`

## `follows`

| Column Name          | data type | details                         |
|:--------------------:|:----------:|:------------------------------:|
| `id`                 | integer    | not null, primary key          |
| `follower_id`        | integer    | not null, indexed, foreign key |
| `user_following_id`  | integer    | not null, indexed, foreign key |
| `created_at`         | datetime   | not null                       |
| `updated_at`         | datetime   | not null                       |

* `follower_id` and `user_following_id` references `users`
