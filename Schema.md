### Users
| column name     | datatype  | constraints                | index |
|-----------------|-----------|----------------------------|-------|
| id              | integer   | not null, primary key      | Y     |
| fname           | string    | not null                   | N     |
| lname           | string    | not null                   | N     |
| e-mail          | string    | not null, uniqueness: true | Y     |
| password_digest | string    | not null                   | N     |
| session_token   | string    | not null, uniqueness: true | Y     |
| profile_pic     | string    | optional                   | N     |
| updated_at      | timestamp | not null                   | N     |
| company         | string    | optional                   | N     |
| github          | string    | optional                   | N     |
| location        | string    | optional                   | N     |