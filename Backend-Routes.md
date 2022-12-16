# Backend Routes

## HTML

- `GET /` - `StaticPagesController#root`

## API Endpoints

### `admin`

- `ALL /api/admin/*` - admin related routes

### `users`

- `GET /api/users` - get all users
- `POST /api/users` - create new account

### `session`

- `POST /api/session` - login
- `DELETE /api/session` - logout

### `tracks`

- `GET /api/tracks` - get all tracks
- `GET /api/users/:id/tracks` - get a user's tracks
- `GET /api/tracks/:id` - get a track
- `POST /api/tracks` - upload a track
- `PATCH /api/tracks/:id` - edit a track
- `DELETE /api/tracks/:id` - remove a track

### `likes`

- `POST /api/likes` - like a track/playlist
- `DELETE /api/likes/:id` - remove a like from liked track/playlist

### `profiles`

- `GET /api/profiles/:id` - get a user profile
- `PATCH /api/profiles/:id` - edit a user profile

### `artists`

- `GET /api/artists` - get artists

### `albums`

- `GET /api/users/:id/albums` - get user's albums
- `GET /api/albums/:id` - get an album
- `PATCH /api/albums/:id` - edit an album

### `playlists`

- `GET /api/users/:id/playlists`
- `GET /api/playlists/:id`
- `POST /api/playlists`
- `PATCH /api/playlists/:id`
- `DELETE /api/playlists/:id`

### `comments`

- `GET /api/tracks/:id/comments` - get track's comments
- `GET /api/playlists/:id/comments` - get playlist's comments
- `DELETE /api/comments/:id` - remove a comment
- `PATCH /api/comments/:id` - edit a comment

### `images` ?

### `follows` ?

- `GET /api/users/:id/follows` - get user's follows

### `tags`

- `GET /api/tags` - get tags
- `GET /api/tags/:id/tracks` - get tracks by tag
