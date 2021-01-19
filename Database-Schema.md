# Database Schema

## `users` table
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `artist_id`       | integer   | foreign_key, indexed       |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


* indexed on `username`, `unique: true`
* indexed on `email`, `unique: true`
* indexed on `session_token`, `unique: true`
* indexed on `artist_id`


## `artists` table
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `artist`      | string    | not null, indexed     |
| `description` | string    | not null              |
| `location` | string| not null|
|`bio`| string | not null|
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null                    |


* indexed on `artist`

## Albums Table
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null              |
| `album`     | string    | not null, indexed     |
| `artist_id` | integer   | not null, foreign_key |
| `genre`     | string    | not null              |
| `created_at`  | datetime  | not null            |
| `updated_at`  | datetime  | not null            |

* indexed on `album`

## Tracks Table
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null              |
| `track`     | string    | not null, indexed     |
| `album_id`  | integer   | not null, foreign_key |
| `track_no`  | integer   | not null              |
| `created_at`      | datetime  | not null        |
| `updated_at`      | datetime  | not null        |

* indexed on `track`

## Purchased Tracks Table
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null              |
| `user_id`   | integer   | not null, foreign_key |
| `track_id`  | integer   | not null, foreign_key |
| `created_at`      | datetime  | not null        |
| `updated_at`      | datetime  | not null        |

## Follows Table
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null              |
| `user_id`   | integer   | not null, foreign_key |
| `artist_id` | integer   | not null, foreign_key |
| `created_at`      | datetime  | not null        |
| `updated_at`      | datetime  | not null        |
