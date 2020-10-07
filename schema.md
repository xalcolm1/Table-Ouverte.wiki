# users

| column name     | data type | details   |
|-----------------|-----------|-----------|
| id              | integer   | not null, primary key | 
| session_token   | string    | not null, unique, indexed | 
| username        | string    | not null, unique, indexed |
| email           | string    | not null, unique, indexed |
| password_digest | string    | not null |
| image_url       | string    | |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

# resturants

| column name     | data type | details   |
|-----------------|-----------|-----------|
| id              | integer   | not null, primary key | 
| name            | string    | not null, |
| address         | string    | not null|
| phone number    | integer   |  |
| cuisine         | string    |  |
| image_url       | string    | |


# reviews
| column name     | data type | details   |
|-----------------|-----------|-----------|
| id              | integer   | not null, primary key | 
| rating          | integer   |  |
| title           | string    | not null |
| body            | text      | not null |
| user_id         | integer   | not null, foreign key|
| resturant_id    | integer   | not null, foreign key|

* user_id references users
* resturant_id references resturants