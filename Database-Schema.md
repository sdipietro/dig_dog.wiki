# users

|     column name | data type | details                   |
|----------------:|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| first_name      | string    | not null                  |
| last_name       | string    | optional                  |
| email           | string    | not null, indexed, unique |
| bio             | string    | optional                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many authored_comments
* has_many authored_likes
* has_many videos
* has_many in_follows, foreign_key: followee_id - followers table
* has_many out_follows, foreign_key: follower_id - followers table
* has_many followers as a followee through in_follows - followers table
* has_many following as a follower through out_follows - followers table

# videos

| column name | data type | details                        |
|------------:|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| video_url   | string    | not null                       |
| description | string    | optional                       |
| creator_id  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on creator_id
* has_many comments
* has_many likes, as: :imageable
* belongs_to creator, foreign_key: creator_id - users table

# comments

| column name | data type | details                        |
|------------:|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign key |
| video_id    | integer   | not null, indexed, foreign key |
| body        | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on user_id
* index on video_id
* has_many :likes, as: :imageable
* belongs_to author, foreign_key: author_id - users table
* belongs_to video, foreign_key: video_id - videos table

# likes

| column name | data type | details                        |
|------------:|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
|imageable_id | integer   | not null, indexed, foreign key |
|likeable_type| string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on user_id
* index on video_id
* belongs_to author, foreign_key: user_id - users table
* belongs_to imageable, foreign_key: imageable_id polymorphic: true - videos/comments table

# followers

| column name | data type | details                        |
|------------:|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| followee_id | integer   | not null, indexed, foreign key |
| follower_id | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on followee_id
* index on follower_id
* belongs_to followee, foreign_key: followee_id - users table
* belongs_to follower, foreign_key: follower_id - users table