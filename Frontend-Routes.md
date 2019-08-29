<Root> 
  <App>
    <NavBar>
    (Main Components)
    <AudioPlayer>

`Main Component Routes`

/login
  -SessionForm
/signup
  -SessionForm
/users
  -UserIndex
/users/:userId
  -Profile
  -UserUploads
/songs
  -SongsIndex
/songs/new
  -SongForm
/songs/:songId
  -SongShow
/songs/:songId/edit
  -EditSongForm
/playlists
  -PlaylistIndex
/playlists/:playlistId
  -PlaylistShow
/playlists/:playlistId/edit
  -EditPlaylistForm
/playlists/new
  -CreatePlaylistForm
