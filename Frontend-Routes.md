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
    - ProfileNavComponent
    - ProfileInfoComponent
  - TrackIndex
    - TrackIndexItem
- /tracks/new
  - TrackForm (modal)
- /tracks/:trackId
  - TrackShow
  - CommentForm
- /tracks/:trackId/edit
  - TrackForm (modal)

## Bonus frontend routes
- /discover
  - PlaylistIndex (contains playlists of playlists and playlists of tracks)
    - PlaylistIndexItem
      - PlaylistIndexItem
      - TrackIndexItem
- /playlists/:playlistId/new
  - PlaylistForm (modal)
- /playlists/:playlistId
  - PlaylistShow
  - CommentForm
- /playlists/:playlistId/edit
  - PlaylistForm (modal)