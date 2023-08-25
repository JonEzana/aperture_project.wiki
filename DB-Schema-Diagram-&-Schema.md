# **Database Schema Diagram**

<img width="890" alt="aperature_dbdiagram" src="https://github.com/JonEzana/aperture/assets/127240118/0436d4c1-b9d3-4709-9e42-4b32e0f692dc">

# **Database Schema**

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| firstName         | string    | not null,                 |
| lastName          | string    | not null,                 |
| username          | string    | not null,                 |
| profilePic        | string    | not null,                 |
| bio               | string    | not null,                 |
| hashedPassword    | string    | not null,                 |
| email             | string    | not null, indexed, unique |
| created_at        | datetime  | not null                  |
| updated-at        | datetime  | not null                  |


## `albums`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| userId            | integer   | not null, foreign key     |
| title             | string    | not null,                 |
| description       | string    | not null,                 |
| thumbnailUrl      | string    | not null,                 |
| created_at        | datetime  | not null                  |
| updated-at        | datetime  | not null                  |

* `userId` references `users` table


## `photos`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| userId            | integer   | not null, foreign key     |
| albumId           | integer   | not null, foreign key     |
| url               | string    | not null,                 |
| title             | string    | not null,                 |
| description       | string    | not null,                 |
| previewImg        | boolean   | not null,                 |
| favoriteCount     | integer   | not null,                 |
| created_at        | datetime  | not null                  |
| updated-at        | datetime  | not null                  |

* `userId` references `users` table
* `albumId` references `albums` table


## `comments`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| userId            | integer   | not null, foreign key     |
| photoId           | integer   | not null, foreign key     |
| comment           | string    | not null,                 |
| created_at        | datetime  | not null                  |

* `userId` references `users` table
* `photoId` references `photos` table

## `favorites`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| photoId           | integer   | not null, foreign key     |
| userId            | integer   | not null, foreign key     |

* `photoId` references `photos` table
* `userId` references `users` table
