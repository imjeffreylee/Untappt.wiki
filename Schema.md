USERS
| COLUMN NAME   | DATA TYPE | DETAILS                   |
|---------------|-----------|---------------------------|
| id            | integer   | not null, primary key     |
| username      | string    | not null, indexed, unique |
| session_token | string    | not null, indexed, unique |
| created_at    | datetime  | not null                  |
| updated_at    | datetime  | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

DRINKS
| COLUMN NAME | DATA TYPE | DETAILS                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| drink_name  | string    | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
* author_id references users
* index on drink_name

CHECKINS
| COLUMN NAME | DATA TYPE | DETAILS                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| drink_id    | integer   | not null, indexed, foreign key |
| ratings     | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* user_id references users
* index on author_id
* drink_id references drinks
* index on drink_id

BREWERIES
| COLUMN NAME  | DATA TYPE | DETAILS                   |
|--------------|-----------|---------------------------|
| id           | integer   | not null, primary key     |
| brewery_name | string    | not null, indexed, unique |
| city         | string    | not null, unique          |
| state        | string    | not null, unique          |
| created_at   | datetime  | not null                  |
| updated_at   | datetime  | not null                  |
* index on brewery_name
