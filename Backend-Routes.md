# backend Routes 

## Unauthorized users: 
#### Login 
 * `/api/auth/login`
  * login as a user 

#### Sign up 
 * `/api/auth/signup`
  * sign up to be a user

## Authorized user: 
#### Logout 
 * `/logout` 
  * logout of your current session 

#### User profile page 
 * `/api/users/:userId`
  * access user information for profile

#### Posts: 
* `/api/posts/`  
  * Get all posts

* `/api/posts/`  
  * Create a new post 

* `/api/post/:postId` 
  * View a specific post 

* `/api/post/:postId`
  * Edit a specific post

* `/api/post/:postId`
   * Delete a specific post 

#### Comments: 
* `/api/posts/postId/comments`  
  * Get all comments for a post

* `/api/posts/postId/comment`  
  * Create a new comment 

* `/api/comment/:commentId` 
  * View a specific comment  

* `/api/comment/:commentId` 
  * Edit a specific comment

* `/api/comment/:commentId` 
  * Delete a specific comment 