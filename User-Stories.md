# User Stories

## User Story 1: Login

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

* User will login via email and password.
* User will login via `/login` route.
* User will be redirected to the `/` homepage.
* If the user doesn't exist yet, error messages will be displayed.
* If the user enters the wrong password, error messages will be displayed.

### Login Criteria

1. **Given** that I'm a logged-out user...
  * **When** I and I try to access the `/` route I will be redirected to the `/login` route
    * **Then** there will be a login form with an email and password field and a "Login" button to submit the form.

  * **When** I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
    * **Then** I will see an error message `Invalid Login: Credentials Incorrect.`

  * **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
    * **Then** I will see an error message `Invalid Login: Please Use a Valid Email`

  * **When** I try to fill out the form with a valid email and password and press Enter or press the "Login" button
    * **Then** I will be redirected to the homepage at the `/` route.

2. **Given** that I am a logged-in user
  * **When** I refresh the homepage at the `/` route
    * **Then** I will still be logged in

3. **Given** that I am a logged-out user
  * **When** I try to navigate to the homepage at the `/` route
    * **Then** I will be redirected to the `/login` homepage to login or signup. 


***

## User Story 2: Logout

As an authorized user, I want to be able to logout of the website via a button, so that I can close my session.

* User will logout via `/logout` button.
* User will be redirected to the `/login` splash page.

### Logout Criteria

1. **Given** that I'm a logged-in user...

* **When** I am on the website,
  * **Then** there will be a button to logout located within the navbar.

* **When** I click the `logout` button,
  * **Then** I will be logged out, my session will be terminated, and I will be redirected to the `/login` homepage.

***

## User Story 3: Sign Up

As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access the EDCGear website.

* User will register via `/signup` route.
* User will be redirected to the `/` homepage with a notification saying they've signed in.
* Users will signup using an email, username, and password.
* If the password does not match password requirements, display the message `Invalid password`.
* If the password does not match the confirm password, display the message `Passwords do not match`.
* If the email provided exists in the database, display the message `Provided email is already associated with an account.`
* If the username provided exists in the database, display the message `Provided username is already associated with an account.`

### Sign Up Criteria

1. **Given** that I'm a logged-out user without an existing account...
  * **When** I'm on the `/signup` route
    * **Then** there will be a signup form with an email, password, and confirm password field and a "Sign Up" button to submit the form.

  * **When** I try to fill out the form with a password that does not match password requirements and press Enter or press the "Sign Up" button
    * **Then** I will see an error message stating `Invalid password`.

  * **When** I try to fill out the form with a password and a confirm password that do not match, and press Enter or press the "Sign Up" button
    * **Then** I will see an error message stating `Passwords do not match`.

  * **When** I try to fill out the form with an email address that already exists in the database and press Enter or press the "Sign Up" button
    * **Then** I will see an error message stating `Provided email is already associated with an account.`

  * **When** I try to fill out the form with an invalid email address and press Enter or press the "Sign Up" button
    * **Then** I will see an error message stating `Invalid email address`.

  * **When** I try to fill out the form with a username that already exists in the database and press Enter or press the "Sign Up" button
    * **Then** I will see an error message stating `Provided username is already associated with an account.`

  * **When** I have an empty field and press Enter or press the "Sign Up" button
    * **Then** I will see an error message stating `Please provide a valid email address, username, and password`.

***

## User Story 4: Login Page for Unauthorized Users

As an unauthorized user, I will not be able to access the home page of EDCGear, or any posts and/or comments.

* An unauthorized user cannot access the homepage via the `/` route or any other content unless the user is logged in.
* If the user tries to access the home route without being logged in they will be redirected to the `/login` to login or signup.
* User will be able to access footer links to navigate to developer GitHub and LinkedIn.

### Unauthorized Homepage/login Criteria

1. **Given** that I'm an unauthorized user...
  * **When** I'm on the `/login` route
    * **Then** I will see a login form with a link to the signup form and a footer with links to navigate to the developers GitHub and LinkedIn profile.

  * **When** I click any of the footer links,
    * **Then** I will be redirected to a page displaying developers's GitHub and LinkedIn profile.

  * **When** I login via the login form and click submit,
    * **Then** I will be redirected to the `/` route.

  * **When** I click on the Sign Up button,
    * **Then** I will be redirected to the `/signup` route to complete a signup form

***

## User Story 5: Home Page for Authorized Users

As an authorized user, I want to be able to access the home page of EDCGear, so that I can see the thread of posts and comments.

* User accesses the homepage via the `/` route.
* User will see a thread of posts and comments.
* User will be able to access footer links to search developer profiles.

### Authorized Homepage Criteria

1. **Given** that I'm a signed-in user...
  * **When** I'm on the `/` route
    * **Then** I will see a thread of posts/comments/likes, a navbar with options to sign out, and a footer with links to search developer profiles.

  * **When** I click any of the footer links,
    * **Then** I will be redirected to an external page displaying the developer's profiles.

  * **When** I click on the Sign Out button on the navbar,
    * **Then** I will be signed out and redirected to the `/login` route.

  * **When** I click on any posts,
    * **Then** I will be redirected to a page containing the contents and details of that post.

***

## User Story 6: Posts for Authorized Users

As an authorized user, I want to be able to create new posts, edit my posts, and delete posts.

* User will create new posts via `/post/new` route.
* User will be able to view all posts they have made via `/user/:userId` route.
* User will be able to edit published post via `/post/:postId/edit` route.
* User will be able to delete published post via `/products/:productId/delete` route.

### Products Criteria

1. **Given** that I'm a user...
(bonus)* **When** I'm on the `/user/:userId` route,
  * **Then** there will be a list of posts that I have posted, with an `edit` and `delete` button for each post. 

* **When** I'm on the `/` route,
  * **Then** there will be a thread of posts from all users and a `post` button to create a new post, with an `edit` and `delete` button for 
 each post that the user has created.

* **When** I click the `post` button to create a new post,
  * **Then** I will be redirected to the `/post/new` route, where I can fill out a form to create a new post.

* **When** I click the `edit` button for a post,
  * **Then** I will be redirected to the `/post/:postId/edit` route.

* **When** I click the `delete` button for a product,
  * **Then** the selected post will be deleted, and the contents of the `/` route will refresh.

* **When** I'm on the `/post/new` route,
  * **Then** I will see a form that will receive information related to the post I am posting. This will include an `image URL` input, `caption` textarea, and a `submit` button that I can click to submit the post.

* **When** I try to submit the `new` form with missing image URL,
  * **Then** I will see an error message stating `Please provide an image for your product`.

* **When** I try to submit the `new` form with a missing product caption,
  * **Then** I will see an error message stating `Please provide a caption for your post`.

* **When** I successfully submit the `new` form with the requisite data,
  * **Then** I will be redirected to the `/` route showing the newly created post.

* **When** I'm on the `/post/:postId/edit` route,
  * **Then** I will see a form that is prefilled with information from the post. This will include the `image URL` and `caption` inputs as well as a `submit` button that I can click to submit the edits.

* **When** I delete the `image URL` and try to submit the `edit` form with missing content,
  * **Then** I will see an error message stating `Please provide an image for your post`.

* **When** I delete the `caption` and try to submit the `edit` form with missing content,
  * **Then** I will see an error message stating `Please provide a caption for your post`.

* **When** I successfully submit the `edit` form with the requisite data,
  * **Then** I will be redirected to the `/products/:productId` route showing the successfully edited story.

***

## User Story 7: Products for Unauthorized Users

As an unauthorized user, I should not be unable to post new products, edit any posted products, or delete any posted products. I will, however, have the option to add posted products to my shopping cart.

* Unauthorized users will not have permissions to post, edit, or delete products but they will be able to add products to their shopping carts.

### Unauthorized User Products Criteria

1. **Given** that I'm an unathorized user...

* **When** I'm on the `/products/:productId` route I will be able to view all the details for the posted product and be able to add the product to my shopping cart.

***

## User Story 8: Authorized User Reviews

As an authorized user, I should be able to leave a review on any posted product that I have purchased, or edit/delete any reviews that I have made on any posted product, so that I can interact with other users' content and provide insight to other customers.

### Authorized User Reviews Criteria

1. **Given** that I'm an authorized user...
* **When** I'm on a `/products/:productId` route,
  * **Then** there will be a list of reviews made under that specific product.
  * **Then** there will be an option to add more reviews without causing a refresh/redirect.

* **When** I'm on a `/products/:productId` route and there is a review that I have previously made,
  * **Then** there will be an option to edit my review without causing a refresh/redirect.
  * **Then** there will be an option to delete my review without causing a refresh/redirect.

***

## User Story 9: Unauthorized User Reviews

As an unauthorized user, I should not be able to create new reviews, edit any existing reviews, or delete any existing reviews.

* Unauthorized users will not have permissions to create, edit, or delete reviews.

### Unauthorized User Reviews Criteria

1. **Given** that I'm an unauthorized user...

* **When** I'm on the `/products/:productId` route,
  * **Then** there will be a list of posted reviews made by authorized users under that specific product.

*** 

## User Story 10: Search

As an unauthorized or authorized user, I will be able to utilize the search bar within the navigation to locate products associated with my search query.

* Users will be redirected to `/search/:searchQuery` after submitting a search query within the site that lists products associated with their query 

### User Search Criteria

1. **Given** that I'm a user...

* **When** I'm on the `/search/:searchQuery` route,
  * **Then** there will be a list of products associated to my query made by authorized users.

*** 

## User Story 11: Shopping Cart

As an unauthorized or authorized user, I will be able to add posted products to my shopping cart from the `/products/productId` route.

* Users will be redirected to `/shoppingCart` after clicking on the cart icon in the navigation bar that will display all products added to the shopping cart by the current session user 

### Authorized User Shopping Cart Criteria

1. **Given** that I'm an authorized user...

* **When** I'm on the `/shoppingCart` route,
  * **Then** there will be a list of products that I added to my cart.
  * **Then** I will have the option to Checkout and upon clicking it I will be redirected to the `shoppingCart/checkout` route where I will confirm my payment and submit my purchase

*** 

### Unauthorized User Shopping Cart Criteria

1. **Given** that I'm an unauthorized user...

* **When** I'm on the `/shoppingCart` route,
  * **Then** there will be a list of products that I added to my cart.
  * **Then** I will have the option to Checkout and upon clicking it I will be redirected to the `/signup` route where I will be asked to sign up to the website so that I can create an account and make purchases
  * **Then** After signing up, my shopping cart data will persist and I will be able to move forward with my purchase as an authorized user

*** 
