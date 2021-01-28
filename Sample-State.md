```js

{
    entities: {
      users: {
          1: {
              id: 1,
                  username: "mus1cL0vr",
                  profile_pic: "picture.url"
                  artistFollow: [artistId, 234, 34, 234]
                  ownedAlbums" [albumId, 123, 34, 2, 5]
              }
        },
      artists: {        
          1: {
              id: 1,
              userId: 74,
              artist: "Wilco",
              artistPic: 'picture.url'
              bio: "info about the artist"
              albums: [(albumIds), 243,23,5,7,89], // 
              location: "La",
             
          }
        },
      albums: {
          id: {
              id: 1,
              artistId: 1,
              albumName: "Yankee Hotel Foxtrot",
              artwork: 'albumart.url',
              description: 'info about the album.' 
              price: 9.99,
              release: 20200101 // Datetime,
              albumOwners: [userId, 23,423,34,8,9,3,6],
              genreId: [array of ids?] // unsure how to 
          }
      },
      tracks: {
          id: {
              id: 1,
              albumId: 1
              songTitle: "Wonderwall",
              trackNumber: 3,
              trackLength: //time in minutes,
              trackUrl: "hostedMusic.com"
    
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
  