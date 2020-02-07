# users

|     column name | data type | details                   |
|----------------:|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, primary key     |
| email           | string    | not null, primary key     |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

# videos

| column name | data type | details                        |
|------------:|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | string    | not null                       |
| creator_id  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* creator_id references users
* index on creator_id

# likes

| column name | data type | details                        |
|------------:|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| video_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* user_id references users
* video_id references chirps
* index on [:video_id, :user_id], unique: true