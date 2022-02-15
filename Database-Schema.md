![db_schema](https://user-images.githubusercontent.com/80999718/153994720-d0975fb6-a2df-495b-9e44-d45a177f633f.png)

## Users

| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| username       | VARCHAR(50)   | NOT NULL, UNIQUE |
| email          | VARCHAR(255)  | NOT NULL, UNIQUE |
| imageUrl       | VARCHAR(255)  | NOT NULL         |
| hashedPassword | VARCHAR       | NOT NULL         |
| createdAt      | TIMESTAMP     | NOT NULL         |
| updatedAt      | TIMESTAMP     | NOT NULL         |


## Posts

## Followers

## Likes

## Comments 