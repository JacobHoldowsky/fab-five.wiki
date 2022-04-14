# Splash

* `GET /`: Gets home page where a user can signup, login or login as a demo user

# Auth/Users

* `GET api/auth`: Authenticates a user
* `POST api/auth/signup`: Creates a new user and logs them in
* `POST api/auth/login`: Logs a user in
* `GET api/auth/logout`: Logs a user out
* `GET api/auth/unauthorized`: Logs a user out Returns unauthorized JSON when flask-login authentication fails


# Posts

* `GET /api/posts`: Gets a list of all followed posts
* `GET /api/posts/<int:post_id>`: Gets a post detail page
* `POST /api/posts`: Creates a post
* `POST /api/posts/<int:post_id>`: Updates a post
* `DELETE /api/posts/<int:post_id>`: Deletes a post

# Post Comments

* `GET api/post_comments/<int:post_id>`: Gets all post_comments for a post
* `POST api/post_comments/<int:post_id>`: Creates a post_comment
* `POST api/post_comments/<int:post_id>/edit`: Updates a post_comment
* `DELETE api/post_comments/<int:comment_id>`: Deletes a post_comment

# Teams

* `GET /api/teams/`: Gets a list of all teams
* `GET /api/teams/<int:team_id>`: Gets a team detail page
* `POST /api/teams/`: Creates a team
* `POST /api/teams/<int:team_id>`: Updates a team
* `DELETE /api/teams/<int:team_id>`: Deletes a team

# Team Comments

* `GET api/team_comments/<int:team_post_id>`: Gets all team_comments for a post
* `POST api/team_comments/<int:team_post_id>`: Creates a team_comment
* `POST api/team_comments/<int:team_post_id>/edit`: Updates a team_comment
* `DELETE api//team_comments/<int:team_comment_id>`: Deletes a team_comment