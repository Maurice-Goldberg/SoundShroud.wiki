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
  - TrackIndex
    - TrackIndexItem
- /users/:userId
  - ProfileComponent
  - TrackIndex
    - TrackIndexItem
- /tracks/new
- /tracks/:trackId
- /tracks/:trackId/edit