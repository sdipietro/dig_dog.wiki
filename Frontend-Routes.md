## Hierarchy
* Root
  * App
    * NavBa#
    * Main
    * Aside(footer)
## Frontend Routes
* /
  * Feed(if logged in else redirect to Splash)

* /signup
  * SessionForm

* /login
  * SessionForm

* /users/:userId
  * UserProfile

* /videos/new
  * PostVideoForm

* /videos/:videoId
  * VideoShow

* /videos/:videoId/edit
  * VideoEditForm