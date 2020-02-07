## HTML
* Get / - StaticPagesController#root
## API Endpoints
### users
* GET /api/users - returns all users
* GET /api/users/:user_id - returns a specific user
* POST /api/users - creates a user
* PATCH /api/users/:user_id - edits a specific user's information
### session
* POST /api/session - sign in
* DELETE /api/session - sign out
### videos
* GET /api/videos - returns all videos from users that the current user follows
* GET /api/users/:user_id - returns all videos of a specific user
* GET /api/videos/:video_id - returns a specific video
* POST /api/video - creates a new video
* PATCH /api/videos/:video_id - edits a post
* DELETE /api/videos/:video_id - deletes a video
### comments
* POST /api/videos/:video_id - creates a comment
* DELETE /comments/:comment_id - deletes a comment
### likes
* POST /api/videos/:video_id/likes - like a video
* DELETE /api/videos/:video_id/likes/:like_id - unlike a video
### followers
* POST /api/followers - follows a user
* DELETE /api/followers/:follower_id - unfollows a user