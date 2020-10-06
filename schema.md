users

| column name     | data type | details   |
|-----------------|-----------|-----------|
| id              | integer   | not null, primary key | 
| session_token   | string    | not null, unique, indexed | 
| username        | string    | not null, |
| password_digest | string    | not null, unique, indexed|

resturants

| column name     | data type | details   |
|-----------------|-----------|-----------|
| id              | integer   | not null, primary key | 
| name            | string    | not null, |
| owner_id        | bigint    | not null, |



likes
| column name     | data type | details   |
|-----------------|-----------|-----------|
| id              | integer   | not null, primary key | 
| title           | string    | not null, |
| user_id         | bigint    | not null, |



reviews
| column name     | data type | details   |
|-----------------|-----------|-----------|
| id              | integer   | not null, primary key | 
| rating         | integer    |  |
| title           | string    | not null, |
| user_id         | bigint    | not null, |