# Schema

## `Users`


|  Column        | `dataType` | `details`         |
|----------------|:--------:|-----------------|
| `id`             | integer  | primary,notNull |
| `username`       | string   | required, unique|
| `session_token`   | string   | required, unique|
| `password_digest` | string   | required        |

## `Songs`

|  Column     | dataType | details    |
|-------------|:--------:|------------|
| `id`             | integer  | primary,notNull |
| `title`       | string   | required, unique in scope of artistId   |
| `album_name`   | string   | required   |
| `artist_id`    | string  | required   |
| `playlist_id`  | integer  | optional   |


## `Playlists`

|  Column     | dataType | details    |
|-------------|:--------:|------------|
| `id`             | integer  | primary,notNull |
| `title`       | string   | required, unique in scope of userId  |
| `user_id`      | integer   | required   |

## `Comments`

|  Column     | dataType | details    |
|-------------|:--------:|------------|
| `id`        | integer  | primary,notNull |
| `body`        | string   | required   |
| `user_id`      | integer  | required   |
| `song_id`      | integer  | required   |


## `Follows` 

|  Column     | dataType | details    |
|-------------|:--------:|------------|
| `id`             | integer  | primary,notNull |
| `followee_id`  | integer  | required   |
| `follower_id`  | integer  | required   |

## `Playlist_Songs` 

|  Column     | dataType | details    |
|-------------|:--------:|------------|
| `id`             | integer  | primary,notNull |
| `playlist_id`  | integer  | required   |
| `song_id`  | integer  | required   |
| `user_id`  | integer  | required   |