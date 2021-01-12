```js

{
    entities: {
      users: {
          1: {
              id: 1,
                  username: "mus1cL0vr",
                  profile_pic: "picture.url"
                  artistFllw: [artistId, 234, 34, 234]
                  ownedAlbums" [albumId, 123, 34, 2, 5]
              }
        },
      artists: {        
          1: {
              id: 1,
              artist: "Wilco",
              artistPic: 'picture.url'
              artistBlurb: "info about the artist"
              fanFllw: [userId, 243,23,5,7,89]
          }
        },
      albums: {
          id: {
              id: 1,
              title: "Yankee Hotel Foxtrot",
              artwork: 'albumart.url',
              blurb: 'info about the album.' 
              price: 9.99,
              release: 20200101 // Datetime
              albumOwners: [userId, 23,423,34,8,9,3,6]
          }
      },
      tracks: {
          id: {
              id: 1,
              albumId: 1
              songTitle: "Wonderwall",
              trackNumber: 3,
              trackLength: //time in minutes,
              genere: "rock"
          }
      },
        purchasedTracks: {
            1: {
                userId: 1,
                trackId: 2342
            }
        }
          followsTable: {
            23: {
                artistId: 23
                userId: 1,
            }
        }
        
    },
    ui: {
      modal: login/logout,
      audioPlayer: paused/playing,
    },
    errors: {
      login: ["Incorrect username/password"],
      search: ["No artist/album/track found"],
    },
    session: { currentUserId: 2 }
  }
 ```
  