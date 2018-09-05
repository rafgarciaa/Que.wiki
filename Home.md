# Wait-why Database Schema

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
| column name       | data type   | details                  |
|:------------------|:-----------:|:-------------------------|
| `id`              | integer     | not null, primary key    |
| `title`           | string      | not null                 |
| `body`            | text/string | not null                 |
| `author_id`       | integer     | not null, foreign key    |
| `topic_id`        | integer     | not null, foreign key    |
| `created_at`      | datetime    | not null                 |
| `updated_at`      | datetime    | not null                 |

+ `author_id` references Users table
+ `topic_id` references Topics table

## `Topics`
| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `name`            | string      | not null                  |
| `created_at`      | datetime    | not null                  |
| `updated_at`      | datetime    | not null                  |

+ not sure what to include here ?

## `Answers`
| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `body`            | text        | not null                  |
| `question_id`     | integer     | not null, foreign key     |
| `user_id`         | integer     | not null, foreign key     |
| `created_at`      | datetime    | not null                  |
| `updated_at`      | datetime    | not null                  |

+ `question_id` references Questions table
+ `user_id` references Users table

## `Comments`
| column name         | data type   | details                   |
|:--------------------|:-----------:|:--------------------------|
| `id`                | integer     | not null, primary key     |
| `body`              | text        | not null                  |
| `answer_id`         | integer     | not null, foreign key     |
| `user_id`           | integer     | not null, foreign key     |
| `created_at`        | datetime    | not null                  |
| `updated_at`        | datetime    | not null                  |

+ `answer_id` references Answers table
+ `user_id` references Users table
