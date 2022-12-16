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
- `has_one image, as imageable`
- `has_many activities, as recordable`

## `artists`

| column name   | data type | details                        |
| :------------ | :-------: | :----------------------------- |
| `id`          |  integer  | not null, primary key          |
| `user_id`     |  integer  | not null, indexed, foreign key |
| `name`        |  string   | not null                       |
| `is_verified` |  boolean  | not null, default false        |

- `belongs_to user`
- `has_one image, as imageable`

## `albums`

| column name    | data type | details                        |
| :------------- | :-------: | :----------------------------- |
| `id`           |  integer  | not null, primary key          |
| `title`        |  string   | not null                       |
| `description`  |   text    |                                |
| `release_date` |  string   |                                |
| `user_id`      |  integer  | not null, indexed, foreign key |

- `belongs_to user`
- `has_one image, as imageable`
- `has_many likes, as likeable`
- `has_many tags, as taggable`
- `has_many activities, as recordable`

## `genres`

| column name | data type | details                   |
| :---------- | :-------: | :------------------------ |
| `id`        |  integer  | not null, primary key     |
| `name`      |  string   | not null, indexed, unique |
| `label`     |  string   | not null, indexed, unique |

- `has_many tracks`
- `has_many playlists`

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
- `has_many comments`
- `has_many likes, as likeable`
- `has_many tags, as taggable`
- `has_many activities, as recordable`

## `playlists`

| column name    |   data type   | details                        |
| :------------- | :-----------: | :----------------------------- |
| `id`           |    integer    | not null, primary key          |
| `user_id`      |    integer    | not null, indexed, foreign key |
| `genre_id`     |    integer    |                                |
| `title`        |    string     | not null                       |
| `permalink`    |    string     | not null                       |
| `context`      | string (enum) | not null, default `playlist`   |
| `release_date` |    string     |                                |
| `privacy`      |    string     | not null, default `public`     |

- `belongs_to user`
- `belongs_to genre`
- `has_one image, as imageable`
- `has_many activities, as recordable`
- `has_many likes, as likeable`
- `has_many tags, as taggable`

## `images`

| column name      | data type | details           |
| :--------------- | :-------: | :---------------- |
| `url`            |  string   | not null          |
| `imageable_id`   |  integer  | not null, indexed |
| `imageable_type` |  string   | not null, indexed |

- `belongs_to imageable, polymorphic`

## `likes`

| column name     | data type | details               |
| :-------------- | :-------: | :-------------------- |
| `id`            |  integer  | not null, primary key |
| `user_id`       |  integer  | not null, indexed     |
| `likeable_id`   |  integer  | not null, indexed     |
| `likeable_type` |  string   | not null, indexed     |

- `belongs_to likeable, polymorphic`

## `comments`

| column name | data type | details                        |
| :---------- | :-------: | :----------------------------- |
| `id`        |  integer  | not null, primary key          |
| `body`      |   text    | not null                       |
| `user_id`   |  integer  | not null, indexed, foreign key |
| `track_id`  |  integer  | not null, indexed, foreign key |

- `belongs_to user`
- `belongs_to track`
- `has_many activities, as recordable`

## `follows`

| column name            | data type | details                        |
| :--------------------- | :-------: | :----------------------------- |
| `id`                   |  integer  | not null, primary key          |
| `follower_id` (self)   |  integer  | not null, indexed, foreign key |
| `followee_id` (friend) |  integer  | not null, indexed, foreign key |

- `belongs_to follower`
- `has_many followees`
- `has_many activities, as recordable`

## `tags`

| column name     | data type | details                   |
| :-------------- | :-------: | :------------------------ |
| `id`            |  integer  | not null, primary key     |
| `label`         |  string   | not null, indexed, unique |
| `taggable_id`   |  integer  | not null, indexed         |
| `taggable_type` |  string   | not null, indexed         |

- `belongs_to taggable, polymorphic`

## `activities`

| column name       | data type | details               |
| :---------------- | :-------: | :-------------------- |
| `id`              |  integer  | not null, primary key |
| `recordable_id`   |  integer  | not null, indexed     |
| `recordable_type` |  string   | not null, indexed     |
| `action`          |  string   | not null              |

- `belongs_to recordable, polymorphic`
