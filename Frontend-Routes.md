## Components
- Root
  - App
    - Navbar
    - Main content
    - Play controls footer panel

``javascript
## Routes
- /
  - Splash
- /signin (modal)
  - SessionForm
- /signup (modal)
  - SessionForm
- /discover
  - PlaylistIndex (contains playlists of playlists and playlists of tracks)
    - PlaylistIndexItem
      - PlaylistIndexItem
      - TrackIndexItem
- /users/:userId
  - ProfileComponent
  - TrackIndex
    - TrackIndexItem
- /tracks/new
  - TrackForm (modal)
- /tracks/:trackId
  - TrackShow
- /tracks/:trackId/edit
  - TrackEdit (modal)
``