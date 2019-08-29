# State Shape

```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "DonnieLove",
                image_url: http://image/donnie.com
            },
            2: {
                id: 2,
                username: "PollyZee"
                image_url: http://image/polly.com
            }
        },
        songs: {
            1: {
                id: 1,
                title: "I'm Seeing Stars",
                albumName: "Five 5ides of Time" ,
                song_url: song/myalbum/track3.com,
                artist_id: 2,
                playlist_id: 3 
            },
            1: {
                id: 2,
                title: "Lo-Res",
                albumName: "Five 5ides of Time",
                song_url: song/myalbum/track4.com,
                artist_id: 2,
                playlist_id: 3 
            }
        },
        comments: {
            1: {
                id: 1,
                body: "this song rox!",
                userId: 2,
                songId: 1,
                created_at: 12:00:00,
                updated_at: 03:00:00  
            }
        },
        playlists: {
            1: {
                id: 1,
                title: "Summer Jamz",
                userId: 1
            }
        },
        follows: {
            1: {
                id: 1,
                followeeId: 1,
                followerId: 2
               
            },
            1: {
                id: 1,
                followeeId: 2,
                followerId: 1
              
            }
        },
        playlist_songs: {
            1: {
                song_id: 1,
                playlist_id: 1,
                user_id: 1
                }
         }
    },
    ui: {
        modalOpen: true,
        loading: true,
        waveForm: true
    },
    session: {
        currentUser: 2
    },
    errors: {
        userErrors: [],
        sessionErrors: [],
        playbackErrors: []
    }
}

```