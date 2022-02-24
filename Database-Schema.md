![db_schema](https://user-images.githubusercontent.com/80999718/155590525-e341be2d-7c9f-465e-aa2d-af53045cb801.png)


## Users

| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| username       | VARCHAR(40)   | NOT NULL, UNIQUE |
| email          | VARCHAR(255)  | NOT NULL, UNIQUE |
| imageUrl       | VARCHAR(255)  | NOT NULL         |
| hashedPassword | VARCHAR(255)  | NOT NULL         |


## Posts

| column name | data type    | details       |
|-------------|--------------|---------------|
| id          | INTEGER      | PK, NOT NULL  |
| userId      | INTEGER      | NOT NULL      |
| imageUrl    | VARCHAR(255) | NOT NULL      |
| body        | TEXT         |               |
| createAt    | TIMESTAMP    | NULL          |
| updatedAt   | TIMESTAMP    | NULL          |
* userId references users

## Comments 

| column name | data type | details       |
|-------------|-----------|---------------|
| id          | INTEGER   | PK, NOT NULL  |
| userId      | INTEGER   | NOT NULL      |
| postId      | INTEGER   | NOT NULL      |
| body        | TEXT      | NOT NULL      |
| createAt    | TIMESTAMP | NULL          |
| updatedAt   | TIMESTAMP | NULL          |
* userId references users
* postId references posts




#(BONUS)
## Likes

| column name | data type | details       |
|-------------|-----------|---------------|
| id          | INTEGER   | PK, NOT NULL  |
| userId      | INTEGER   | NOT NULL      |
| postId      | INTEGER   | NOT NULL      |
| commentId   | INTEGER   | NOT NULL      |
| createAt    | TIMESTAMP | NOT NULL      |
| updatedAt   | TIMESTAMP | NOT NULL      |
* userId references users
* postId references posts
* commentId references comments 

## Followers
| column name | data type | details       |
|-------------|-----------|---------------|
| id          | INTEGER   | PK, NOT NULL  |
| userId      | INTEGER   | NOT NULL      |
| followerId  | INTEGER   | NOT NULL      |
| createAt    | TIMESTAMP | NOT NULL      |
| updatedAt   | TIMESTAMP | NOT NULL      |
* userId references users
* followerId references users 