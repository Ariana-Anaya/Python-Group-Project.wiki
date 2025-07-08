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
| id          | integer   | not null, primary key            |
| owner_id    | integer   | not null, foreign key            |
| name        | string    | not null                          |
| address     | string    | not null                          |
| city        | string    | not null                          |
| state       | string    | not null                          |
| zip_code    | string    | not null                          |
| price_range | decimal   | not null                          |
| category    | string    | not null                          |
| description | text      |                                   |

* `owner_id` references `users` table

## `reviews`

| column name  | data type | details                           |
|--------------|-----------|-----------------------------------|
| id           | integer   | not null, primary key            |
| user_id      | integer   | not null, foreign key            |
| business_id  | integer   | not null, foreign key            |
| rating       | integer   | not null                          |
| content      | text      |                                   |

* `user_id` references `users` table  
* `business_id` references `businesses` table

## `images`

| column name  | data type | details                           |
|--------------|-----------|-----------------------------------|
| id           | integer   | not null, primary key            |
| user_id      | integer   | not null, foreign key            |
| business_id  | integer   | not null, foreign key            |
| url          | string    | not null                          |

* `user_id` references `users` table  
* `business_id` references `businesses` table
