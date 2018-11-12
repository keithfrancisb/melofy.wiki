# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - Shows the user information of the logged in user and the user's playlists, saves, and follows
* `POST /api/users` - Sign up

### `session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

### `artists`
* `GET /api/artists` - Get all artists (filtered by user)
* `GET /api/artists/:artist_id` - Get specific artist information based on given id.

### `albums`
* `GET /api/albums` - Get all albums (filtered by user)
* `GET /api/albums/:album_id` - Get specific album information based on given id.

### `songs`
* `GET /api/songs` - Get all songs (filtered by user)
* `GET /api/songs/:song_id` - Get specific song information based on given id.

### `playlists`
* `GET /api/playlists` - Get all playlists (filtered by user)
* `GET /api/playlists/:playlist_id` - Get specific playlist information based on given id.
* `POST /api/playlists/:playlist_id` - Create new playlist
* `DELETE /api/playlists/:playlist_id` - Delete a playlist

### `playlist-songs`
* `POST /api/playlist-songs` - Add song to playlist
* `DELETE /api/playlist-songs/:playlist_song_id` - Remove song from playlist

### `artist-follows`
* `POST /api/artist-follows` - Create a follow for an artist
* `DELETE /api/follows/:follow_id` - Remove a follow for an artist

### `playlist-follows`
* `POST /api/follows` - Create a follow for an a playlist
* `DELETE /api/follows/:follow_id` - Remove a follow for a playlist

### `user-follows`
* `POST /api/follows` - Create a follow for a user
* `DELETE /api/follows/:follow_id` - Remove a follow for an artist/playlist
