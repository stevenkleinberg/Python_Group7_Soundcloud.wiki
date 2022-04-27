![SoundCloud DB Diagram](https://user-images.githubusercontent.com/95706331/165646243-8241c2ee-577f-468c-b336-5812c9d27737.png)

# **Database Schema**

## `users`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| email          | string    | not null, indexed, unique |
| hashedPassword | string    | not null,                 |
| displayName    | string    | not null,                 |
| avatarUrl      | string    |                           |
| bannerUrl      | string    |                           |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

## `songs`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id | integer   | not null, primary key |
| title | string    | not null              |
| userId      | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `users` table

## `fauxcomments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| content       | string    | not null              |
| userId        | integer   | not null, foreign key |
| fauxCommentId | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `userId` references `users` table
* `fauxCommentId` references `fauxcomments` table

## `fauxlikes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, indexed, foreign key |
| fauxTweetId   | integer   | indexed, foreign key           |
| fauxCommentId | integer   | indexed, foreign key           |

* `userId` references `users` table
* `fauxTweetId` references `fauxtweets` table
* `fauxCommentId` references `fauxcomments` table
