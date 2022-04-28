
![SoundCloud DB Diagram](https://user-images.githubusercontent.com/95706331/165827183-a8a6cf1a-d114-4efa-b8d5-8d8e66014f23.png)


# **Database Schema**

## `Users`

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

## `Songs`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id | integer | not null, primary key |
| title | string | not null |
| audioUrl | string | not null |
| userId | integer | not null, foreign key |
| description | string |  |
| imageUrl | string |  |
| createdAt  | datetime  | not null              |
| updatedAt  | datetime  | not null              |

* `userId` references `Users` table

## `Comments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| content       | string    | not null              |
| userId        | integer   | not null, foreign key |
| songId | integer   | not null, foreign key |
| commentId | integer   | not null, foreign key |
| songTimestamp | datetime  |  |
| createdAt    | datetime  | not null              |
| updatedAt    | datetime  | not null              |

* `userId` references `Users` table
* `songId` references `Songs` table
* `commentId` references `Comments` table

## `SongsLikes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, indexed, foreign key |
| songId   | integer   | indexed, foreign key           |

* `userId` references `Users` table
* `songId` references `Songs` table

## `Playlists`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name | string    | not null              |
| userId        | integer   | not null, foreign key |
| imageUrl | string |   |
| description | string    |   |
| createdAt    | datetime  | not null              |
| updatedAt    | datetime  | not null              |

* `userId` references `Users` table


## `SongsPlaylists`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| songId   | integer   | indexed, foreign key           |
| playlistId  | integer   | not null, indexed, foreign key |

* `songId` references `Songs` table
* `playlistId` references `Playlists` table


## `SongsLikes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, indexed, foreign key |
| playlistId   | integer   | indexed, foreign key           |

* `userId` references `Users` table
* `playlistId` references `Playlists` table

