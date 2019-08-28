# Schema

## Users


|  Column        | dataType | details         |
|----------------|:--------:|-----------------|
| id             | integer  | primary,notNull |
| username       | string   | required, unique|
| sessionToken   | string   | required, unique|
| passwordDigest | string   | required        |

## Songs

|  Column     | dataType | details    |
|-------------|:--------:|------------|
| id             | integer  | primary,notNull |
| title       | string   | required, unique in scope of artistId   |
| albumName   | string   | required   |
| artistName    | string  | required   |
| playlistId  | integer  | optional   |


## Playlists

|  Column     | dataType | details    |
|-------------|:--------:|------------|
| id             | integer  | primary,notNull |
| title       | string   | required, unique in scope of userId  |
| userId      | integer   | required   |

## Comments

|  Column     | dataType | details    |
|-------------|:--------:|------------|
| id             | integer  | primary,notNull |
| body        | string   | required   |
| userId      | integer  | required   |
| songId      | integer  | required   |


## Follows 

|  Column     | dataType | details    |
|-------------|:--------:|------------|
| id             | integer  | primary,notNull |
| followeeId  | integer  | required   |
| followerId  | integer  | required   |
