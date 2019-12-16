```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        accountName: "Juice WRLD",
        email: "juicewrld@atlanticrecords.com",
        authoredTrackIds: [1, 2],
        authoredCommentIds: [1]
      },
      2: {
        id: 2,
        accountName: "Sunspeaker",
        email: "maurice.g.marion@gmail.com",
        authoredTrackIds: [3],
        authoredCommentIds: [2]
      },
      3: {
        id: 3,
        accountName: "Purr",
        email: "jackandelizaband@gmail.com",
        authoredTrackIds: [4],
        authoredCommentIds: [3]
      }
    },
    tracks: {
      1: {
        id: 1,
        private: false,
        title: "Hear Me Calling",
        filename: "hear_me_calling.wav",
        description: "This is a song about calling your loved ones.",
        authorId: 1,
        commentIds: [2]
      },
      2: {
        id: 2,
        private: false,
        title: "Lucid Dreams",
        filename: "lucid_dreams.wav",
        description: "The viral rap hit about heartbreak.",
        authorId: 1,
        commentIds: []
      },
      3: {
        id: 3,
        private: true,
        title: "Dark Cartoon",
        filename: "dark_cartoon_mix1.wav",
        description: "A chill indie-pop anthem about darkness and light.",
        authorId: 2,
        commentIds: [3]
      },
      4: {
        id: 4,
        private: false,
        title: "Painted Memory",
        filename: "painted_memory.wav",
        description: "The viral indie-rock track taking Spotify playlists by storm.",
        authorId: 3,
        commentIds: []
      }
    },
    trackComments: {
      1: {
         id: 1,
         author_id: 1,
         track_id: 3,
         body: "This track is great!"
      },
      2: {
        id: 2,
        author_id: 2,
        track_id: 1,
        body: "The hook on this song is incredible."
      },
      3: {
        id: 3,
        author_id: 3,
        track_id: 3,
        body: "I really liked this one!"
      }
    }
  },
  ui: {
    loading: true/false,
    trackPlaying: {
      track_id: 1,
      paused: false,
      timeElapsed: 400
    },
    modal: null
  },
  errors: {
    login: ["Incorrect username/password combination"],
    trackForm: ["Track title cannot be blank"],
    sessionErrors: []
  },
  session: { currentUserId: 2 }
}
```

## Bonus sample state (within entities)
```javascript
    trackLikes: {
      1: {
        likerId: 1,
        trackId: 1,
      },
      2: {
        likerId: 1,
        trackId: 2,
      },
      3: {
        likerId: 2,
        trackId: 1,
      },
      4: {
        likerId: 2,
        trackId: 2,
      },
      5: {
        likerId: 3,
        trackId: 3,
      }
    },
    playlists: {
      1: {
        id: 1,
        title: "Juice WRLD's Hot Viral Jams",
        curatorId: 1,
        blurb: "These are some of my most viral, catchy tracks! I hope you enjoy!",
        commentIds: []
      },
      2: {
        id: 1,
        title: "Slick new indie pop",
        curatorId: 2,
        blurb: "Some of the coolest, chillest tracks from up and coming artists.",
        commentIds: []
      }
    },
    playlistLikes: {
      1: {

      },
      2: {

      }
    },
    playlistComments: {
      1: {

      },
      2: {

      }
    }
```