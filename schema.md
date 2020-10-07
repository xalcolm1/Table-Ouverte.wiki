users

| column name     | data type | details   |
|-----------------|-----------|-----------|
| id              | integer   | not null, primary key | 
| session_token   | string    | not null, unique, indexed | 
| username        | string    | not null, |
| password_digest | string    | not null, unique, indexed|
| image_url       | string    | |


resturants

| column name     | data type | details   |
|-----------------|-----------|-----------|
| id              | integer   | not null, primary key | 
| name            | string    | not null, |
| owner_id        | bigint    | not null, |
| address         | string    | not null, indexed|
| image_url       | string    | |



reviews
| column name     | data type | details   |
|-----------------|-----------|-----------|
| id              | integer   | not null, primary key | 
| rating         | integer    |  |
| title           | string    | not null |
| body           | text    | not null |
| user_id         | bigint    | not null, |