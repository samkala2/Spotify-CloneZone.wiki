
```javascript
{
    entities: {
        users: {
            10: {
                id: 10,
                username: "Mavin",
                email: "real_email@appacademy.com",
            }
        },
        artists: {
            56: {
                id: 56,
                name: "Eminem"
            }
        },
        songs: {
            1: {
                id: 1,
                title: "Lose Yourself",
                albumId: 2,
                artistId: 56,
            },
            3: {
                id: 3,
                title: "My Name Is",
                albumId: 4,
                artistId: 56,
            }

        },
        albums: {
            4: {
                id: 4,
                artistId: 56,
            }
            7: {
                id: 7,
                artistId: 56
            }
    },
    playlists: {
            6: {
                id: 6,
                userId: 33,
            },
            8: {
                id: 8,
                userId: 33
            }
    },
    playlistsSongs: {
            3: {
                id: 3,
                playlistId: 33,
                songId: 44,
                songTitle: "First Title"
            },
            8: {
                id: 8,
                playlistId: 33,
                songId: 21,
                songTitle: "Second Title"
            }
    },

    follows: {
            5: {
                id: 5,
                userId: 54,
                artistId: 71,
            },
            8: {
                id: 8,
                userId: 54,
                artistId: 77,
            }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        signup: ["password is less than 6 characters", "username already taken"]
    },
    session: { currentUserId: 1 }

    }
}
```