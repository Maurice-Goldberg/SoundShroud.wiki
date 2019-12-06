# Database Schema

## Users:
* id
* account_name
* email
* password_digest
* session_token
* created_at
* updated_at
    * _index on account_name, unique: true_
    * _index on email, unique: true_
    * _index on session_token, unique: true_


## Tracks:
* id
* private (boolean)
* title
* description
* filename
* author_id
* created_at
* updated_at
    * _author_id references users_
    * _index on author_id_

## Comments:
* id
* author_id
* track_id
* body
* created_at
* updated_at
    * _author_id references users_
    * _index on author_id_
    * _track_id references tracks_
    * _index on track_id_ 

## Playlists:
* id
* title
* curator_id
* blurb
* created_at
* updated_at
    * _curator_id references users_
    * _index on curator_id_
    * _track_id references tracks_
    * _index on track_id_

## Likes:
* id
* user_id
* track_id
* playlist_id
* created_at
* updated_at
    * _user_id references users_
    * _index on user_id_
    * _track_id references tracks_
    * _index on track_id_
    * _playlist_id references playlists_
    * _index on playlist_id_

# Additional bonus features (not included in sample state or routes at the moment)

## Reposts:
* id
* user_id
* track_id
* playlist_id
* created_at
* updated_at
    * _user_id references users_
    * _index on user_id_
    * _track_id references tracks_
    * _index on track_id_
    * _playlist_id references playlists_
    * _index on playlist_id_

## Follows:
* id
* follower_id
* followed_id
* created_at
* updated_at
    * _follower_id references users_
    * _index on follower_id_
    * _followed_id references users_
    * _index on followed_id_