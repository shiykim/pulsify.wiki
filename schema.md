# `users`

| column name   | data-type | details |
| :---          |   :---:   |   ---:  |
| `id`          | integer   | not null, primary key|
| `username`    | string    | not null, indexed |
| `email`       | string    | not null, indexed, unique |
| `img_url`     | string    | not null      |
| `password_digest`| string | not null      |
| `session_token`  | string | not null, indexed, unique |     
| `created_at` | datetime   | not null |
| `created_at` | datetime   | not null |

* index on `username, unique: true`
* index on `session_token, unique: true`

# ` artists`

| column name  | data-type  | details |
| :---         |   :---:    |   ---:  |
| `id`         | integer    | not null, primary key|
| `name`       | string     | not null |
| `img_url`    | string     | not null |    
| `created_at` | datetime   | not null |
| `created_at` | datetime   | not null |

# `albums`

| column name  | data-type  | details |
| :---         |   :---:    |   ---:  |
| `id`         | integer    | not null, primary key|
| `artist_id`  | string     | not null, indexed, foreign key|
| `title`      | string     | not null | 
| `img_url`    | string     | not null | 
| `release_date` | string   | not null |
| `genre`      | string     | not null, default: pop |   
| `created_at` | datetime   | not null |
| `created_at` | datetime   | not null |

* `artist_id` references `artist`
* index on `artist_id`

# `songs`

| column name  | data-type  | details |
| :---         |   :---:    |   ---:  |
| `id`         | integer    | not null, primary key|
| `artist_id`  | string     | not null, indexed, foreign key|
| `album_id`   | string     | not null, indexed, foreign key|
| `title`      | string     | not null | 
| `song_url`   | string     | not null |  
| `length`     | string     | not null |    
| `created_at` | datetime   | not null |
| `created_at` | datetime   | not null |

* `artist_id` references `users`
* `album_id` references `albums`
* index on `artist_id` and `album_id`

# `playlists`

| column name  | data-type  | details |
| :---         |   :---:    |   ---:  |
| `id`         | integer    | not null, primary key|
| `author_id`  | string     | not null, indexed, foreign key|
| `title`      | string     | not null |  
| `image_url`  | string     | not null |    
| `created_at` | datetime   | not null |
| `created_at` | datetime   | not null |

* `author_id` references `users`
* index on `author_id`

# `playlist_songs`

| column name  | data-type  | details |
| :---         |   :---:    |   ---:  |
| `id`         | integer    | not null, primary key|
| `playlist_id` | string    | not null, indexed, foreign key|
| `song_id`     | string    | not null, indexed, foreign key |   
| `created_at` | datetime   | not null |
| `created_at` | datetime   | not null |

* `playlist_id` references `albums`
* `song_id` references `songs`
* index on `playlist_id` and `song_id`

# `follows`

| column name      | data-type  | details |
| :---             |   :---:    |   ---:  |
| `id`             | integer    | not null, primary key|
| `followable_id`  | integer    | not null, indexed, foreign key|
| `followable_type`| string     | not null, indexed, foreign key |   
| `created_at`     | datetime   | not null |
| `created_at`     | datetime   | not null |


## notes 
* genre used internally to create dynamic playlists on the explore page/group album. default genre?  
* in order to create mechanism for follows -> polymorphic association? (follow: user, artist, playlist)