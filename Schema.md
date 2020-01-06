## `users`
| **column name** | **data type** | **details** |
| :---            |     :---:     | :---          |
| `id`             | integer     | not null, primary key    |
| `name`           | string      | not null, indexed       | 
| `email`          | string      | not null, indexed, unique| 
| `password_digest`| string      | not null| 
| `session_token`  | string      | not null, indexed, unique|
| `created_at`     | datetime    | not null|
| `updated_at`     | datetime    | not null|
* index on `name, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `feeds`
| **column name** | **data type** | **details** |
| :---            |     :---:     | :---          |
| `id`             | integer     | not null, primary key    |
| `title`          | string      | not null, unique| 
| `user_id`        | integer     | not null, indexed, foreign key|
| `created_at`     | datetime    | not null|
| `updated_at`     | datetime    | not null|
* `user_id` references `users`
* index on `user_id`

## `sources`
| **column name** | **data type** | **details** |
| :---            |     :---:     | :---          |
| `id`             | integer    | not null, primary key    |
| `name`           | string     | not null, indexed, unique| 
| `url`            | string     | not null, unique| 
| `feed_id`        | integer    | not null, foreign key| 
| `created_at`     | datetime   | not null|
| `updated_at`     | datetime   | not null|
* `feed_id` references `feeds`

## `articles`
| **column name** | **data type** | **details** |
| :---            |     :---:     | :---          |
| `id`             | integer     | not null, primary key    |
| `title`          | string      | not null, indexed| 
| `author`         | string      | not null| 
| `summary`        | text     |not null|
| `url`            | string      | not null|
| `source_id`        | string      | not null, foreign key |
| `created_at`     | datetime    | not null|
| `updated_at`     | datetime    | not null|

* `source_id` references `sources`

## `reads`
| **column name** | **data type** | **details** |
| :---            |     :---:     | :---          |
| `id`             | integer     | not null, primary key    |
| `read`           | boolean     | not null | 
| `reader_id`    | string      | not null, foreign key| 
| `article_id`   | string      | not null, foreign key|
| `created_at`     | datetime    | not null|
| `updated_at`     | datetime    | not null|

* `reader_id` references `users`
* `article_id` references `articles`





