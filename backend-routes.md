# backend routes

## HTML 
* `GET / StaticPagesController#root`

## API Endpoints 
### `users`
* `GET /api/users` - returns the user information 
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out 

### `artist`
* `GET /api/artist` - returns all artists
* `GET /api/artist/:id` - return single artist 

### `album`
* `GET /api/album` - returns all albums
* `GET /api/album/:id` - return single album 

### `song`
* `GET /api/song` - returns all songs
* `GET /api/song/:id` - return single song 

### `playlist`
* `GET /api/playlist` - returns the users' playlists
* `GET /api/playlist/:id` - returns playlist 
* `POST /api/playlist` - create a playlist
* `DELETE /api/playlist` - delete playlist
* `PATCH /api/playlist` - edits playlist

### `playlist_songs`
* `POST /api/playlist/:playlist_id/song` - adds song to playlist
* `DELETE /api/playlist/:playlist_id/song` - deletes song off playlist

**notes** 
- should albums routes be nested under artists? 
