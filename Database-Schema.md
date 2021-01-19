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

## `albums` table
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null              |
| `album`     | string    | not null, indexed     |
| `artist_id` | integer   | not null, foreign_key, indexed |
| `genre_id`     | integer    | foreign_key, not null, indexed     |
| `album_blurb` | string|  | 
| `created_at`  | datetime  | not null            |
| `updated_at`  | datetime  | not null            |


* indexed on `album`
* indexed on `artist_id`
* indexed on `genre_id`

## `tracks` table
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null              |
| `track`     | string    | not null, indexed     |
| `album_id`  | integer   | not null, foreign_key |
| `track_no`  | integer   | not null              |
| `created_at`      | datetime  | not null        |
| `updated_at`      | datetime  | not null        |

* indexed on `track`
* indexed on `artist_id`

## `purchased_tracks` table
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null              |
| `user_id`   | integer   | not null, foreign_key, indexed |
| `track_id`  | integer   | not null, foreign_key, indexed |
| `created_at`      | datetime  | not null        |
| `updated_at`      | datetime  | not null        |
* indexed on `track_is`
* indexed on `user_id`

## `follows` table
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null              |
| `user_id`   | integer   | not null, foreign_key, indexed |
| `artist_id` | integer   | not null, foreign_key, indexed |
| `created_at`      | datetime  | not null        |
| `updated_at`      | datetime  | not null        |
* indexed on `user_id`
* indexed on `artist_id`

## `genres` table
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null              |
| `genre`  | string  | not null, unique |
| `created_at`      | datetime  | not null        |
| `updated_at`      | datetime  | not null        |


