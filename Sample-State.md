```js

{
    entities: {
      users: {
          1: {
              id: 1,
                  username: "mus1cL0vr",
                  profile_pic: "picture.url"
              }
        },
      artists: {        
          1: {
              id: 1,
              artist: "Wilco",
              artistPic: 'picture.url'
              artistBlurb: "info about the artist"
          }
        },
      albums: {
          id: {
              id: 1,
              title: "Yankee Hotel Foxtrot",
              artwork: 'albumart.url',
              blurb: 'info about the album.' 
              price: 9.99,
              release: 20200101 // Date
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
        
      },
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
  