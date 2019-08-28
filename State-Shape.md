# State Shape

```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "DonnieLove"
            },
            2: {
                id: 2,
                username: "PollyZee"
            }
        },
        songs: {
            1: {
                id: 1,
                title: "I'm Seeing Stars",
                albumName: "Five 5ides of Time" ,
                artistId: 2,
                playlistId: 3 
            },
            1: {
                id: 2,
                title: "Lo-Res",
                albumName: "Five 5ides of Time",
                artistId: 2,
                playlistId: 3 
            }
        },
        comments: {
            1: {
                id: 1,
                body: "this song rox!",
                userId: 2,
                songId: 1
            }
        },
        playlists: {
            1: {
                id: 1,
                title: "Summer Jamz",
                userId: 1,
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