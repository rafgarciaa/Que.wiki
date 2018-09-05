# Database Schema

## `Users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `Questions`
| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `title`           | string      | not null                  |
| `body`            | text/string | not null, indexed         |
| `author_id`       | integer     | not null, foreign key     |
| `topic_id`        | integer     | not null, foreign key     |
| `created_at`      | datetime    | not null                  |
| `updated_at`      | datetime    | not null                  |

+ index on `author_id`
+ `author_id` references users
+ `topic_id` references topic

## `Answers`
| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `created_at`      | datetime    | not null                  |
| `updated_at`      | datetime    | not null                  |


## `Comments`
| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `created_at`      | datetime    | not null                  |
| `updated_at`      | datetime    | not null                  |

