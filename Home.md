Welcome to the Tumblr-Fullstack-Project wiki!

Database Schema 
<br><br>
**Users**

|  column name  | data type |          details          |
|:-------------:|:---------:|:-------------------------:|
| id            | integer   | not null, primary key     |
| username      | string    | not null, indexed, unique |
| email         | string    | not null, unique          |
| password      | string    | not null                  |
| session_token | string    | not null, indexed, unique |
| created_at    | datetime  | not null                  |
| updated_at    | datetime  | not null                  |


<br><br>
**Posts** (add type - text, link, photo)

| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not null, primary key          |
| body        | string    | not null                       |
| author_id   | string    | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


<br><br>
**Notes** 

| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not null, primary key          |
| author_id   | string    | not null, indexed, foreign key |
| post_id     | string    | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |



Followers table (joins) user can have many followers, and many followees (self-join)
follower id
followee id (ref user table)

has many - has many association