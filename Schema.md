## 'users'
| **column name** | **data type** | **details** |
| :---            |     :---:     | :---          |
| `id`             | integer     | not null, primary key    |
| `email`          | string      | not null, indexed, unique| 
| `password_digest`| string      | not null, indexed, unique| 
| `session_token`  | string      | not null, indexed, unique|
| `created_at`     | datetime    | not null, indexed, unique|
| `updated_at`     | datetim     | not null, indexed, unique|

* index on `email, unique: true`
* index on `session_token, unique: true`

## 'feeds'
| **column name** | **data type** | **details** |
| :---            |     :---:     | :---          |
| `id`             | integer     | not null, primary key    |
| `title`          | string      | not null, indexed, unique| 
| `description`    | text        | not null, indexed, unique| 
| `url`            | string      | not null, indexed, unique|
| `created_at`     | datetime    | not null, indexed, unique|
| `updated_at`     | datetime    | not null, indexed, unique|


## 'sources'
| **column name** | **data type** | **details** |
| :---            |     :---:     | :---          |
| `id`             | integer     | not null, primary key    |
| `email`          | string      | not null, indexed, unique| 
| `password_digest`| string      | not null, indexed, unique| 
| `session_token`  | string      | not null, indexed, unique|
| `created_at`     | string      | not null, indexed, unique|
| `updated_at`     | string      | not null, indexed, unique|

## 'articles'
| **column name** | **data type** | **details** |
| :---            |     :---:     | :---          |
| `id`             | integer     | not null, primary key    |
| `email`          | string      | not null, indexed, unique| 
| `password_digest`| string      | not null, indexed, unique| 
| `session_token`  | string      | not null, indexed, unique|
| `created_at`     | string      | not null, indexed, unique|
| `updated_at`     | string      | not null, indexed, unique|

## 'reads'
| **column name** | **data type** | **details** |
| :---            |     :---:     | :---          |
| `id`             | integer     | not null, primary key    |
| `email`          | string      | not null, indexed, unique| 
| `password_digest`| string      | not null, indexed, unique| 
| `session_token`  | string      | not null, indexed, unique|
| `created_at`     | string      | not null, indexed, unique|
| `updated_at`     | string      | not null, indexed, unique|





