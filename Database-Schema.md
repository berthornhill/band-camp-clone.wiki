# Database Schema

## Users Table
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `profile_pic_url` | string    |                           |
| `artist_id`       | integer   | foreign_key               |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


* indexed on `username`, `unique: true`
* indexed on `email`, `unique: true`
* indexed on `session_token`, `unique: true`


## Artists Table
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `artist`      | string    | not null, indexed     |
| `description` | string    | not null              |
| `album_art_url`| string   |                    |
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
| `artist_id` | integer   | not null, foreign_key |
| `album_id`  | integer   | not null, foreign_key |
| `track_url` | string    | not null              |
| `track_no`  | integer   | not null              |
| `created_at`      | datetime  | not null        |
| `updated_at`      | datetime  | not null        |

* indexed on `track`

## Purchased Tracks Table
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `user_id`   | integer   | not null, foreign_key |
| `track_id`  | integer   | not null, foreign_key |

## Follows Table
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `user_id`   | integer   | not null, foreign_key |
| `artist_id` | integer   | not null, foreign_key |
