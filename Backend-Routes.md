# Frontend Routes 

## Unauthorized users: 
#### Login 
* `/api/auth/login`

#### Sign up 
* `/api/auth/signup`

## Authorized user: 
#### Logout 
* `/logout` 

#### User profile page 
 * `/api/users/:userId`
  * access user information for profile

#### Posts: 
* `/api/posts`  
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