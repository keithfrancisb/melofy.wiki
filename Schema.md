# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null, indexed         |
| `last_name`       | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `songs`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `artist_id`          | integer   | not null, indexed, foreign key |
| `album_id`           | integer   | not null, indexed, foreign key |
| `description`        | string    |                                |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `artist_id` references `artists`
+ `album_id` references `albums`

+ index on `artist_id`
+ index on `album_id`

## `artist`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `description`     | string    |                                |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `albums`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `artist_id`          | integer   | not null, indexed, foreign key |
| `description`        | string    |                                |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `artist_id` references `artists`
+ index on `artist_id`

## `playlists`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `user_id`            | integer   | not null, indexed, foreign key |
| `description`        | string    |                                |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ index on `user_id`

## `user_follows`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `follower_id`        | integer   | not null, indexed, foreign key |
| `followee_id`        | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `follower_id` references `users`
+ `followee_id` references `users`
+ index on `follower_id`
+ index on `followee_id`

## `artist_follows`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `artist_id`          | integer   | not null, indexed, foreign key |
| `user_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ `artist_id` references `artists`
+ index on `user_id`
+ index on `artist_id`

## `playlist_follows`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `playlist_id`        | integer   | not null, indexed, foreign key |
| `user_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ `playlist_id` references `playlists`
+ index on `user_id`
+ index on `playlist_id`

## `playlisted_songs`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `playlist_id`        | integer   | not null, indexed, foreign key |
| `song_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `song_id` references `songs`
+ `playlist_id` references `playlists`
+ index on `song_id`
+ index on `playlist_id`