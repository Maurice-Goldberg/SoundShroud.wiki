```javascript
{
  entities: {
    tracks: {
      1: {
        id: 1,
        private: false,
        title: "Hear Me Calling",
        file_name: "hear_me_calling.wav",
        author_id: 1
      },
      2: {
        id: 2,
        private: false,
        title: "Lucid Dreams",
        filename: "lucid_dreams.wav",
        author_id: 1
      },
      3: {
        id: 3,
        private: true,
        title: "Dark Cartoon",
        filename: "dark_cartoon_mix1.wav",
        author_id: 2
      },
      4: {
        id: 4,
        private: false,
        title: "Painted Memory",
        filename: "painted_memory.wav",
        author_id: 3
      }
    },
    users: {
      1: {
        id: 1,
        account_name: "Juice WRLD",
        email: "juicewrld@atlanticrecords.com",
        authoredTrackIds: [1, 2]
      },
      2: {
        id: 2,
        account_name: "Sunspeaker",
        email: "maurice.g.marion@gmail.com",
        authoredTrackIds: [3]
      },
      3: {
        id: 3,
        account_name: "Purr",
        email: "jackandelizaband@gmail.com",
        authoredTrackIds: [4]
      }
    },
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
    trackReposts: {
      1: {
        reposterId: 2,
        trackId: 1
      },
      2: {
        reposterId: 3,
        trackId: 3
      }
    },
    follows: {
      1: {
        followerId: 2,
        followedId: 1
      },
      2: {
        followerId: 3,
        followedId: 2
      },
      3: {
        followerId: 2,
        followedId: 3
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    trackForm: ["Track title cannot be blank"]
  },
  session: { currentUserId: 2 }
}
```