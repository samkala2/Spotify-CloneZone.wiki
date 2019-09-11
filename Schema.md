## `users` 

|Column Name | Data Type | Details |
|------------| --------- | ------- |
|`id`        |	integer  | not null, primary key, indexed|
|`username`  |	string	 | not null|
|`email`     |  string	 | not null, unique|
|`password_digest`| string | not null|
|`session_token`|	string   | not null, unique|

* index on `email, unique: true`
* index on `session_token, unique: true`
* user has many `playlists`
* user has many `followed artists`


## `artists` 

|Column Name | Data Type | Details |
|------------| --------- | ------- |
|`id`        |	integer  | not null primary key, indexed|
|`name`      |	string   | not null|


* index `on title, name`
* artist has many `songs`
* artist has many `albums`



## `songs` 

|Column Name | Data Type | Details |
|------------| --------- | ------- |
|`id`        |	integer  | not null primary key, indexed|
|`title`     |	string   | not null|
|`album_id`  |	integer	 | not null|
|`artist_id` |  integer	 | not null|
|`length` |  integer	 | not null|

* index on `title, album_id, artist_id`
* song belongs to `album, to artist`
* song belongs to many `playlists`


## `albums` 

|Column Name | Data Type | Details |
|------------| --------- | ------- |
|`id`        |	integer  | not null primary key, indexed|
|`artist_id` |	integer  | not null|
|`name` |	string   | not null|

* index on `artist_id`
* album belongs to `an artist`
* album has many `songs`



## `playlists` 

|Column Name | Data Type | Details |
|------------| --------- | ------- |
|`id`        |	integer  | not null primary key, indexed|
|`user_id`   |	integer   | not null|
|`name` |	string   | not null|


* index on `user_id`
* playlist belongs to a `user`
* playlist has many `songs`



## `playlist songs` 

|Column Name | Data Type | Details |
|------------| --------- | ------- |
|`id`        |	integer  | not null primary key, indexed|
|`playlist_id`|	integer   | not null|
|`song_id`|	integer   | not null|
|`ord`|	integer   | optional|


* index on `playlist_id, song_id`
* playlist Song belongs to a `playlist`
* playlist Song belongs to a `song`



## `follows` 

|Column Name | Data Type | Details |
|------------| --------- | ------- |
|`id`        |	integer  | not null primary key, indexed|
|`user_id`   |	integer   | not null|
|`artist_id` |	integer   | not null|


* index on `user_id, artist_id`
* follows belongs to a `user, and belongs to an artist`








