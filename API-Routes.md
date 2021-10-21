# API Routes
Returns JSON and will be used by frontend routes for accessing database from the backend

## User
  * `GET /api/users` - returns a list of users

* Gets specific user
  * `GET /api/users/<int:id>`

## Video
* Get all videos
  * `GET /api/videos` 
* Get specific videos
  * `GET /api/videos/<int:id>` 
* Edit specific video
  * `PATCH /api/videos/<int:id>`
* Delete specific videos
  * `DELETE /api/videos/<int:id>`


## Comments
* Get all comments
  * `GET /api/comments`

* Get specific comment
  * `GET /api/comments/<int:id>`

* Edit specific comment
  * `PATCH /api/comments/<int:id>`

* Delete specific comment
  * `DELETE /api/comments/<int:id>`

* Post new comment
  * `POST /api/comments`

