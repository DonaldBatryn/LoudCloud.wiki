# Schema

## Users


|  Column        | dataType | details         |
|----------------|:--------:|----------------:|
| username       | string   | required, unique|
| sessionToken   | string   | required, unique|
| passwordDigest | string   | required        |

## Songs

|  Column     | dataType | details    |
|-------------|:--------:|-----------:|
| title       | string   | required, unique in scope of artistId   |
| albumName   | string   | required   |
| artistId    | integer  | required   |
| playlistId  | integer  | optional   |


## Playlists

|  Column     | dataType | details    |
|-------------|:--------:|-----------:|
| title       | string   | required, unique in scope of userId  |
| userId      | integer   | required   |

## Comments

|  Column     | dataType | details    |
|-------------|:--------:|-----------:|
| body        | string   | required   |
| userId      | integer  | required   |
| songId      | integer  | required   |


## Follows 

|  Column     | dataType | details    |
|-------------|:--------:|-----------:|
| followeeId  | integer  | required   |
| followerId  | integer  | required   |
