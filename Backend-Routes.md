# HTML
- GET / StaticPagesController#root

# API Endpoints
## users
- GET /api/users - retrieves the user info of tracks (public only) and comments for the User Search feature
- POST /api/users - sign up

## session
- POST /api/session - sign in
- DELETE /api/session - sign out

## tracks
- GET /api/tracks - returns tracks (based on params via user specifications)
- GET /api/tracks/:id - returns track
- POST /api/tracks - creates a track
- PATCH /api/tracks/:id - edit a track
- DELETE /api/tracks/:id - remove a track

## comments
- GET /api/tracks/:trackId/comments - returns comments
- GET /api/tracks/:trackId/comments/:commentsId - returns comment
- POST /api/tracks/:trackId/comments - create a comment
- PATCH /api/tracks/:trackId/comments/:id - edit a comment
- DELETE /api/tracks/:trackId/comments/:id - remove a comment

# Bonus API Endpoints

## playlists

## likes

## reposts

## follows

