# Postgres Database Schema

## `users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `email`           |  string   | not null, indexed, unique |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_one profile`
- `has_one artist` (optional)
- `has_many albums`
- `has_many tracks`
- `has_many comments`
- `has_many playlists`

## `profiles`

| column name    | data type | details                        |
| :------------- | :-------: | :----------------------------- |
| `id`           |  integer  | not null, primary key          |
| `user_id`      |  integer  | not null, indexed, foreign key |
| `display_name` |  string   | not null, indexed, unique      |
| `age`          |  integer  | not null                       |
| `gender`       |  string   | not null                       |
| `location`     |  string   |                                |

- `belongs_to user`
- `has_one_attached photo`

## `genres`

| column name | data type | details                   |
| :---------- | :-------: | :------------------------ |
| `id`        |  integer  | not null, primary key     |
| `name`      |  string   | not null, indexed, unique |
| `label`     |  string   | not null, indexed, unique |

- `has_many tracks`

## `tracks`

| column name   |  data type   | details                        |
| :------------ | :----------: | :----------------------------- |
| `id`          |   integer    | not null, primary key          |
| `user_id`     |   integer    | not null, indexed, foreign key |
| `genre_id`    |   integer    |                                |
| `title`       |    string    | not null                       |
| `artist`      |    string    | not null                       |
| `permalink`   |    string    | not null                       |
| `description` |     text     |                                |
| `caption`     | string (140) |                                |
| `privacy`     |    string    | not null, default `public`     |

- `belongs_to user`
- `belongs_to genre`
- `has_many replies`
- `has_many tags, as taggable`

## `popular_plays`

| column name    | data type | details                        |
| :------------- | :-------: | :----------------------------- |
| `id`           |  integer  | not null, primary key          |
| `user_id`      |  integer  | not null, indexed, foreign key |
| `play_count`   |  integer  | not null, default 0            |

## `recent_plays`

| column name    | data type | details                        |
| :------------- | :-------: | :----------------------------- |
| `id`           |  integer  | not null, primary key          |
| `user_id`      |  integer  | not null, indexed, foreign key |
| `track_id`     |  integer  | not null, indexed, foreign key |

## `replies`

| column name | data type | details                        |
| :---------- | :-------: | :----------------------------- |
| `id`        |  integer  | not null, primary key          |
| `body`      |   text    | not null                       |
| `user_id`   |  integer  | not null, indexed, foreign key |
| `track_id`  |  integer  | not null, indexed, foreign key |

- `belongs_to user`
- `belongs_to track`

## `tags`

| column name     | data type | details                   |
| :-------------- | :-------: | :------------------------ |
| `id`            |  integer  | not null, primary key     |
| `label`         |  string   | not null, indexed, unique |
| `taggable_id`   |  integer  | not null, indexed         |
| `taggable_type` |  string   | not null, indexed         |

- `belongs_to taggable, polymorphic`
