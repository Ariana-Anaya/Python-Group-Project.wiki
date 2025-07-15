# **Database Schema**

## `users`

| column name | data type | details                      |
|-------------|-----------|------------------------------|
| id          | integer   | not null, primary key       |
| username    | string    | not null                    |
| email       | string    | not null, unique           |
| hashed_pw   | string    | not null                    |

## `businesses`

| column name | data type | details                           |
|-------------|-----------|-----------------------------------|
| id          | integer   | not null, primary key             |
| ownerId     | integer   | not null, foreign key             |
| name        | string    | not null                          |
| address     | string    | not null                          |
| city        | string    | not null                          |
| state       | string    | not null                          |
| zip_code    | string    | not null                          |
| price_range | string    | not null                          |
| category    | string    | not null                          |
| description | text      |                                   |
| createdAt   | datetime  |                                   |
| updatedAt   | datetime  |                                   |

* `ownerId` references `users` table

## `reviews`

| column name  | data type | details                           |
|--------------|-----------|-----------------------------------|
| id           | integer   | not null, primary key             |
| userId       | integer   | not null, foreign key             |
| businessId   | integer   | not null, foreign key             |
| rating       | integer   | not null                          |
| content      | text      |                                   |
| createdAt    | datetime  |                                   |
| updatedAt    | datetime  |                                   |

* `userId` references `users` table  
* `businessId` references `businesses` table

## `images`

| column name  | data type | details                           |
|--------------|-----------|-----------------------------------|
| id           | integer   | not null, primary key             |
| userId       | integer   | not null, foreign key             |
| businessId   | integer   | not null, foreign key             |
| url          | string    | not null                          |

* `userId` references `users` table  
* `businessId` references `businesses` table

[Yelp DB Schema Updated.pdf](https://github.com/user-attachments/files/21223853/Yelp.DB.Schema.Updated.pdf)
