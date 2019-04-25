
## Database Schema
<br><br>
## ```users```

| column_name         | data_type | details                   |
|---------------------|-----------|---------------------------|
| ```id```            | integer   | not null, primary key     |
| ```username```      | string    | not null, unique, indexed |
| ```email```         | string    | not null, unique          |
| ```password```      | string    | not null                  |
| ```session_token``` | string    | not null, unique, indexed |
| ```created_at```    | datetime  | not null                  |
| ```updated_at```    | datetime  | not null                  |

* index on ```username, unique: true```
* index on ```session_token, unique: true```


aud, vid, photo, no col(seed)
rails association, 

<br><br>
## ```posts``` 

| column_name      | data_type | details                        |
|------------------|-----------|--------------------------------|
| ```id```         | integer   | not null, primary key          |
| ```type```       | string    | not null                       |
| ```text```       | text      | null                           |
| ```link```       | string    | null                           |
| ```photo```      | string    | null                           |
| ```author_id```  | string    | not null, indexed, foreign key |
| ```created_at``` | datetime  | not null                       |
| ```updated_at``` | datetime  | not null                       |

* ```author_id``` references ```users```
* ```index``` on ```author_id```
* ```type``` has: text, photo, quote, link, chat, audio, video 

<br><br>
## ```notes```

| column_name      | data_type | details                        |
|------------------|-----------|--------------------------------|
| ```id```         | integer   | not null, primary key          |
| ```user_id```    | string    | not null, indexed, foreign key |
| ```post_id```    | string    | not null, indexed, foreign key |
| ```created_at``` | datetime  | not null                       |
| ```updated_at``` | datetime  | not null                       |

* notes are similar to likes
* ```user_id``` references users
* ```post_id``` references posts
* index on ```[:user_id, :post_id], unique: true```



To Do: 
Followers table (joins) user can have many followers, and many followees (self-join)
follower id
followee id (ref user table)

has many - has many associations
