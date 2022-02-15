![DB Schema](image link)

## Users

| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| username       | VARCHAR(50)   | NOT NULL, UNIQUE |
| imageUrl       | VARCHAR(255)  | NOT NULL         |
| email          | VARCHAR (255) | NOT NULL, UNIQUE |
| hashedPassword | VARCHAR       | NOT NULL         |
| createdAt      | TIMESTAMP     | NOT NULL         |
| updatedAt      | TIMESTAMP     | NOT NULL         |


## Posts

## Followers

## Likes

## Comments 