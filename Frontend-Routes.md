## Components
- Root
  - App
    - Navbar
    - Main content
    - Play controls footer panel

## Routes
- /
  - Splash
- /discover (just show some arbitrarily chosen tracks for now)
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
- /upload
  - TrackForm
- /tracks/:trackId
  - TrackShow
  - CommentIndex
    - CommentIndexItem
  - CommentForm
- /logout

## Modals:
- Session form (sign-in, sign-out)
- Edit form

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