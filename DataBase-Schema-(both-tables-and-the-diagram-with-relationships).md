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

<img width="1186" height="674" alt="Yelp DB Schema Updated" src="https://github.com/user-attachments/assets/20a3c1e9-cbb5-4887-88d4-3136673caff4" />
