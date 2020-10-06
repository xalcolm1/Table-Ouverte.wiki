users

| column name     | data type | details   |
|-----------------|-----------|-----------|
| id              | integer   | not null, primary key | 
| session_token   | string    | not null, unique, indexed | 
| username        | string    | not null, |
| password_digest | string    | not null, unique, indexed|

songs

| column name     | data type | details   |
|-----------------|-----------|-----------|
| id              | integer   | not null, primary key | 
| title           | string    | not null, |
| user_id         | bigint    | not null, |


playlists
| column name     | data type | details   |
|-----------------|-----------|-----------|
| id              | integer   | not null, primary key | 
| title           | string    | not null, |
| user_id         | bigint    | not null, |


playlists
| column name     | data type | details   |
|-----------------|-----------|-----------|
| id              | integer   | not null, primary key | 
| title           | string    | not null, |
| user_id         | bigint    | not null, |