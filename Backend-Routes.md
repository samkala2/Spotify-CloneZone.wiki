## HTML
  * `GET /`  `StaticPagesController#root`

## API Endpoints
### `users`
  * `GET /api/users` - returns user information for User Search
  * `GET /api/users/:id` - returns a users profile page
  * `POST /api/users` - sign up

### `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out

### `Songs`
  * `GET /api/songs` - returns filtered songs
  * `GET /api/songs/:song_id` - returns a single song  (double check before delete)


### `Albums`
  * `GET /api/albums` - returns filtered albums
  * `GET /api/albums/:album_id` - returns a single album with songs 
  

### `Artists`
  * `GET /api/artists` - returns filtered artists
  * `GET /api/artists/:artist_id` - returns a single artist 
 

### `Playlists`
  * `GET /api/playlists` - returns filtered playlists
  * `GET /api/playlists/:playlist_id` - returns a single playlist with songs
  * `POST /api/playlists` - create a new playlist
  * `PATCH /api/posts/:playlist_id` - edit a playlist
  * `DELETE /api/posts/:playlist_id` - delete a playlist


