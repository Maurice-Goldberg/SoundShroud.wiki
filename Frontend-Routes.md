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
      - CommentIndex
        - CommentIndexItem
  - TrackIndex
    - TrackIndexItem
- /tracks/new
  - TrackForm (modal)
- /tracks/:trackId
  - TrackShow
  - CommentIndex
    - CommentIndexItem
  - CommentForm
- /tracks/:trackId/edit
  - TrackForm (modal)

## Bonus Routes
- /discover
  - PlaylistIndex (contains playlists of playlists and playlists of tracks)
    - PlaylistIndexItem
      - PlaylistIndexItem
      - TrackIndexItem
- /playlists/:playlistId/new
  - PlaylistForm (modal)
- /playlists/:playlistId
  - PlaylistShow
  - CommentIndex
    - CommentIndexItem
  - CommentForm
- /playlists/:playlistId/edit
  - PlaylistForm (modal)