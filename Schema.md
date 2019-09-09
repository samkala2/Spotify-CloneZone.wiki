## `users` 

|Column Name | Data Type | Details |
|------------| --------- | ------- |
|id          |	integer  | not null primary key, indexed|
|username    |	string	 | not null|
|email	     |  string	 | not null, unique|
|password_digest| string | not null|
|session_token|	string   | not null, unique|

* index on email, unique: true
* index on session_token, unique: true
* users has many playlists
* users has many followed artists


## `artists` 

|Column Name | Data Type | Details |
|------------| --------- | ------- |
|id          |	integer  | not null primary key, indexed|
|name        |	string   | not null|


* index on title, name
* Artist has many songs
* Artist has many albums



## `songs` 

|Column Name | Data Type | Details |
|------------| --------- | ------- |
|id          |	integer  | not null primary key, indexed|
|title       |	string   | not null|
|album_id    |	integer	 | not null|
|artist_id   |  integer	 | not null|

* index on title, album_id, artist_id
* Song belongs to album, to artist
* Song belongs to many playlists


## `albums` 

|Column Name | Data Type | Details |
|------------| --------- | ------- |
|id          |	integer  | not null primary key, indexed|
|artist_id   |	string   | not null|


* index on artist_id
* Album belongs to an artist
* Album has many songs



## `playlists` 

|Column Name | Data Type | Details |
|------------| --------- | ------- |
|id          |	integer  | not null primary key, indexed|
|user_id     |	integer   | not null|


* index on user_id
* Playlist belongs to a user
* Playlist has many songs



## `playlist songs` 

|Column Name | Data Type | Details |
|------------| --------- | ------- |
|id          |	integer  | not null primary key, indexed|
|playlist_id |	integer   | not null|
|song_id |	integer   | not null|


* index on playlist_id, song_id
* Playlist Song belongs to a playlist
* Playlist Song belongs to a song



## `follows` 

|Column Name | Data Type | Details |
|------------| --------- | ------- |
|id          |	integer  | not null primary key, indexed|
|user_id     |	integer   | not null|
|artist_id   |	integer   | not null|


* index on user_id, artist_id
* Follows belongs to a user, and belongs to an artist








