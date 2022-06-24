
![chairbnb](https://user-images.githubusercontent.com/99513086/175610748-e342df31-104c-4ed0-9c22-dde11d1ef38e.png)

-----

## Users
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| username       | varchar   | not null, unique      | 
| email          | varchar   | not null, unique      | 
| hashedPassword | Integer   | not null              | 
| createdAt      | timestamp | not null              | 
| updatedAt      | timestamp | not null              | 



## Chairs
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| name           | varchar   | not null              | 
| price          | integer   | not null              | 
| address        | varchar   | not null              | 
| city           | varchar   | not null              |
| state          | varchar   | not null              |
| userId         | integer   | not null, foreign key | 
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |



## Reviews
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| userId         | integer   | not null, foreign key | 
| chairId        | integer   | not null, foreign key | 
| title          | varchar   | not null              | 
| reviewLine     | varchar   | not null              |
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |



## Favorites
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| chairId        | integer   | not null, foreign key | 
| userId         | integer   | not null, foreign key | 
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |



## Images
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key |  
| chairId        | integer   | not null, foreign key | 
| imgUrl         | varchar   | not null              | 
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |