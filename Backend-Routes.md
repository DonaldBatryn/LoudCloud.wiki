# `users`
`GET api/users` <br>
- returns users index <br> 

`POST api/users` <br>
- signs up user <br>

# `session`
`POST api/session` <br>
- logs user in <br> 

`DELETE api/session` <br>
- logs user out <br>

# `songs`
`GET api/songs` <br>
- returns song index <br> 

`GET api/songs/:songId` <br>
- returns song show page <br> 

`POST api/songs` <br>
- creates new song <br>

`PATCH api/songs/:songId` <br>
- edits song <br>

`DELETE api/songs/:songId` <br>
- deletes song <br>

# `comments`
`POST api/songs/:songId/comments` <br>
- posts comment on a song <br>

`DELETE api/songs/:songId/comments/:commentId` <br>
- removes comment <br>

# `playlists`
`GET api/playlists` <br>
- returns playlist index <br>

`GET api/users/:userId/playlists` <br>
- returns current user's playlists <br>

`POST api/playlists` <br>
- creates new playlist <br>

`PATCH api/playlists/:playlistId` <br>
- edits playlist <br>

`DELETE api/playlists/:playlistId` <br>
- deletes playlist <br>

