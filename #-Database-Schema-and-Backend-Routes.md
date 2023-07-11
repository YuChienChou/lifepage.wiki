# Database Schema and Backend Routes

## Database Schema
![image](https://github.com/YuChienChou/lifepage/assets/108157183/9de81cf0-2c60-465e-adfa-88a9ca7f9a62)

## Backend Routes

### Users
`GET /api/users/`
* Returns the information for all users

`GET /api/users/:id`
* Returns the information for one user

### Sessions
`GET /api/auth/`
* Returns the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

### users
`GET /api/user/:userId`
*Returns the information for the user 


### posts
`GET /api/posts/`
* Returns the information for all posts

`POST /api/post/`
* Creates a new post

`GET /api/post/:id`
* Returns the information for one post

`DELETE /api/post/:id`
* Deletes a post

### Comments
`GET /api/comments/:commentId`
* Returns the information for one comment

`POST /api/users/:userId/comments`
* Create a new comment

`PUT /api/users/:userId/comments/:commentId`
* Edits a comment

`DELETE /api/comments/:id`
* Deletes a comment

### Images
`POST /api/posts/:postId/images/`
* Creates a new image for one post

`DELETE /api/images/:id`
* Deletes an image