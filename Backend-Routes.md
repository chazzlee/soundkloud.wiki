# Backend Routes

## HTML

- `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`

- `GET /api/users` - get all users
- `POST /api/users` - create new account
- `POST /api/user` - check if email exists

### `session`

- `POST /api/session` - login
- `DELETE /api/session` - logout
- `GET /api/session` - get logged in user

### `tracks`

- `GET /api/users/:id/tracks` - get a user's tracks
- `GET /api/tracks/:id` - get a track
- `POST /api/users/:user-id/tracks` - upload a track
- `PUT /api/users/:user_id/tracks/:id` - edit a track
- `DELETE /api/tracks/:id` - remove a track

### `profiles`

- `GET /api/profiles/:id` - get a user profile

### `replies`

- `GET /api/tracks/:id/replies` - get track's comments
- `POST /api/:track_id/comments` - comment on a track

### `discover`
- `GET /api/discover` - get discover page data

### `genres`
- `GET /api/genres` - get all genres

