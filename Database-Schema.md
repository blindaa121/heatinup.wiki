###  ```Users```

| Column          | Data Type    | Details                   |
| --------------- |:------------:| -------------------------:|
| id              | integer      | not null, primary key     |
| username        | string       | not null, indexed, unique |
| email           | string       | not null, indexed, unique |
| password_digest | string       | not null                  |
| session_token   | string       | not null, indexed, unique |
| created_at      | datetime     | not null                  |
| updated_at      | datetime     | not null                  |
 


###  ```Products```
| Column          | Data Type    | Details                   |
| --------------- |:------------:| -------------------------:|
| id              | integer      | not null, primary key     |
| brand           | string       | not null, indexed, unique |
| style           | string       | not null, indexed, unique |
| description     | text         | not null, indexed, unique |
| size            | integer      | not null                  |
| price           | integer      | not null                  |
| created_at      | datetime     | not null                  |
| updated_at      | datetime     | not null                  |

