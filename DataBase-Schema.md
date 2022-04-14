| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| username | string(40)  | not null, unique |
| email | string(255) | not null, unique |
| hashed_password| string | not null|

## Posts

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| img_src | text | not null
| caption | string(150) | not null |
| userId | integer | not null, foreign key references Users |
| playerId | integer | not null, foreign key references Players |
| createdAt | datetime | not null |

## Comments

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| text | text | not null |
| userId | integer | not null, foreign key references Users |
| postId | integer | not null, foreign key references Posts |


## Followers

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| followedId | integer | not null, foreign key references Users |
| followerId | integer | not null, foreign key references Users |