# Frontend Routes 

## Unauthorized users: 
#### Login 
* `/ ` 
* Redirected to `/login`
  * Login form - Redirect to `/`
  * Sign up form button - Redirect to `/signup`

#### Sign up 
* `/signup`
  * Sign up form  


## Authorized user: 
#### Login 
* `/` 
  * Redirects to home 
  * View all posts 


#### User profile page 
 * `/users/:userId`
	*  User profile image and info 
	*  Users posts 

#### Posts: 

* `/posts`  
  * Create a new post 

* `/posts/:postId` 
  * View a specific post 

* `/posts/:postId/edit`
  * Edit a specific post

* `/posts/:postId/delete`
  * Delete a specific post 

#### Comments: 

* `/posts/:postId/comment`  
  * Create a new comment 

* `/comment/:commentId` 
  * View a specific comment  

* `/comment/:commentId/edit` 
  * Edit a specific comment

* `/comment/:commentId/delete` 
  * Delete a specific comment 

