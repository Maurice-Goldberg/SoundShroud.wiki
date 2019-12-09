# Database Schema

## Users:
| Column name     | Data type | Details          |
|-----------------|-----------|------------------|
| id              | integer   | not null         |
| account_name    | string    | not null, unique |
| email           | string    | not null, unique |
| password_digest | string    | not null         |
| session_token   | string    | not null, unique |
| created_at      | datetime  | not null         |
| updated_at      | datetime  | not null         |
* _index on account_name, unique: true_
* _index on email, unique: true_
* _index on session_token, unique: true_


## Tracks:
| Column name | Data type | Constraints      |
|-------------|-----------|------------------|
| id          | integer   | not null         |
| private     | boolean   | not null         |
| title       | string    | not null         |
| account_id  | integer   | not null, unique |
| description | string    |                  |
| created_at  | datetime  | not null         |
| updated_at  | datetime  | not null         |
* _author_id references users_
* _index on author_id_

## Comments:
| Column name | Data type | Constraints      |
|-------------|-----------|------------------|
| id          | integer   | not null         |
| private     | boolean   | not null         |
| title       | string    | not null         |
| description | string    |                  |
| created_at  | datetime  | not null         |
| updated_at  | datetime  | not null         |
| account_id  | integer   | not null, unique |
* _author_id references users_
* _index on author_id_
* _track_id references tracks_
* _index on track_id_ 

# Additional bonus features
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