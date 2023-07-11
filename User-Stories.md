# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a splash page asking me to login again.
      * So that I can easily log out to keep my information secure.

## Posts

### Create posts

* As a logged in user, I want to be able to create new posts with text/images/videos.
  * When I'm on the `/user-post` page:
    * I can write and submit a new post.
      * So that I can share my thoughts and memes with my connections.

### Viewing posts

* As a logged in user, I want to be able to view a selection of the most recent posts.
  * When I'm on the `/posts` page:
    * I can view the ten most recent posts.
      * So that I can read and interact with the thoughts and memes of my connections.

* As a logged in user, I want to be able to view a specific post and its associated comments and likes.
  * When I'm on the `/posts/:id` page:
    * I can view the content of the posts, as well as the associated comments and likes.
      * So that I can read and interact with the thoughts and memes of my connections, and add my own thoughts and memes in the comments.

### Updating posts

* As a logged in user, I want to be able to edit my post by clicking an Edit button associated with the post anywhere that post appears.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id/posts` pages:
    * I can click "Edit" to make permanent changes to posts I have posted.
      * So that I can fix any errors I make in my posts.

### Deleting post

* As a logged in user, I want to be able to delete my post by clicking a Delete button associated with the post anywhere that post appears.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id/posts` pages:
    * I can click "Delete" to permanently delete a post I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.


## Comments

### Create comments

* As a logged in user, I want to be able to create new comments with text/images/videos.
  * When I'm on the `/user-post` page:
    * I can write and submit a new comment under a specific post.
      * So that I can share my thoughts and memes with my connections.

### Viewing comments

* As a logged in user, I want to be able to view a selection of comments of every post.
  * When I'm on the `/posts` page:
    * I can view the the all the comments associated to the post.
      * So that I can read and interact with the thoughts and memes of my connections.

* As a logged in user, I want to be able to view a specific post and its associated comments and likes.
  * When I'm on the `/posts/:id` page:
    * I can view the content of the posts, as well as the associated comments and likes.

### Updating comments

* As a logged in user, I want to be able to edit my comment by clicking an Edit button associated with the comment.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id/posts` pages:
    * I can click "Edit" to make permanent changes to comments I have posted.
      * So that I can fix any errors I make in my comments.

### Deleting comments

* As a logged in user, I want to be able to delete my comment by clicking a Delete button associated with the comment.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id/posts` pages:
    * I can click "Delete" to permanently delete a comment I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.
