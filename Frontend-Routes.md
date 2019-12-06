## Components
- Root
  - App
    - Navbar
    - Main content
    - Play controls footer panel

## Routes
- /
  - Splash
- /signin (modal)
  - SessionForm
- /signup (modal)
  - SessionForm
- /discover
  - PlaylistIndex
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