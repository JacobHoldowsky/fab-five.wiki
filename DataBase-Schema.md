## Users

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

## Post Comments

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| content | string(255) | not null |
| userId | integer | not null, foreign key references Users |
| postId | integer | not null, foreign key references Posts |
| createdAt | datetime | not null |

## Teams

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| city | string(50) | not null |
| name | string(50) | not null |
| logo_src | text | not null |
| userId | integer | not null, foreign key references Users |
| createdAt | datetime | not null |

## Team Comments

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| content | string(255) | not null |
| userId | integer | not null, foreign key references Users |
| teamId | integer | not null, foreign key references Teams |
| createdAt | datetime | not null |

## Players

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| first_name | string(50) | not null |
| last_name | string(50) | not null |
| position | string(2) | not null |
| headshot_src | text | not null |
| inside_rating | integer | not null |
| outside_rating | integer | not null |
| rebound_rating | integer | not null |
| defense_rating | integer | not null |
| hustle_rating | integer | not null |
| passing_rating | integer | not null |
| overall_rating | integer | not null |

## Players Teams

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| playerId | integer | not null, foreign key references Players |
| teamId | integer | not null, foreign key references Teams |