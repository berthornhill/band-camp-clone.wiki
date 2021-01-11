# Database Schema

## Users Table
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `artist_id`       | integer   | foreign_key               |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


* indexed on `username`, `unique: true`
* indexed on `email`, `unique: true`
* indexed on `session_token`, `unique: true`


## Artist Table
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `artist`      | string    | not null, indexed     |
| `description` | string    | not null              |

* indexed on `artist`