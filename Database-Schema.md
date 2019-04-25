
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

<br><br>
## ```followers```

| column_name        | data_type | details                        |
|--------------------|-----------|--------------------------------|
| ```id```           | integer   | not null, primary key          |
| ```followees_id``` | string    | not null, indexed, foreign key |
| ```followers_id``` | string    | not null, indexed, foreign key |
| ```created_at```   | datetime  | not null                       |
| ```updated_at```   | datetime  | not null                       |

* followers is a self-joins table (has-many to has-many)
* ```[:followees_id, :followers_id]``` references users
* ```followees_id``` references users a user is following
* ```followers_id``` references users that are following the user

