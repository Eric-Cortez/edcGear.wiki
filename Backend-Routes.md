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

* `/api/posts/new`  
  * Create a new post 

* `/api/post/:postId` 
  * View a specific post 

* `/api/post/:postId/edit`
  * Edit a specific post

* `/api/post/:postId/delete`
   * Delete a specific post 

#### Comments: 

* `/api/posts/:postId/comment`  
  * Create a new comment 

* `/api/comment/:commentId` 
  * View a specific comment  

* `/api/comment/:commentId/edit` 
  * Edit a specific comment

* `/api/comment/:commentId/delete` 
  * Delete a specific comment 