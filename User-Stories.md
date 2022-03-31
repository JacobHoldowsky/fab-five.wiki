# General

 

 ### As a project manager, I want to see a thorough Readme file so I can learn more about the app.

- [ ] Readme has been completed with a description of the app, screenshots, and plans for the future. See https://github.com/adamLovettApps/JamOut/blob/main/README.md for an example. 


### As a project manager, I want to see a custom favicon so I can find the app amongst other tabs

- [ ] Default Favicon has been updated to a custom image related to the app. See https://www.favicon-generator.org/ for a simple favicon generator 

### As a developer, I want to deploy my starter app to Heroku so that others will have easy access to my application. 

- [ ] The app has been deployed to Heroku

### As a developer, I want to place my Github and LinkedIn link on the home page in order that potential employers and contacts can learn more about me and contact me.

- [ ] About links appear on home page of app

# Authentication

## Sign up

### As a user, I'd like to sign up in order to build and view teams and create and view player posts

- [ ] When not logged in, a link or button appears that reads "Sign up"
- [ ] Clicking on this link/button takes me to the Sign Up form
- [ ] After filling out the form and hitting the submit button, a new account is created
- [ ] Upon successful sign up, the user is logged in and directed to the home page.
- [ ] The screen informs the user that he/she is currently logged in.

## Login

### As a user, I'd like to login to see and build teams and player posts

- [ ] When not logged in, a link or button appears that says "Login".
- [ ] Clicking on this link/button takes me to the Login form
- [ ] After filling out the form and hitting the submit button, user is logged in.
- [ ] Upon login, user is redirected to the home page
- [ ] The screen informs the user that he/she is currently logged in.

## Demo User Login

### As a Project Manager, I'd like to be able to login as a demo user to try out the website

- [ ] On the login form, there is a button that says "Login as a Demo User"
- [ ] When this button is clicked, the user is logged in as a Demo User
- [ ] The user is directed to the home page
- [ ] The screen informs the user that he/she is logged in as a Demo User

## Login error handling

### As a developer, I want my Login form to have good error handling prevent users from logging in with the wrong information

- [ ] if the username/password combination does not match, login fails

### As a user, I want to know what I did wrong when an attempted login fails in order to correct my mistakes with ease

- [ ] An error message is displayed to the user describing which information was incorrect

## Sign up error handling

### As a developer, I want my Sign Up form to have good error handling prevent users from signing up with invalid information

- [ ] if the username already exists, sign up fails
- [ ] if the password does not contain a capital letter, a number, and a special character, sign up fails
- [ ] if the email already exists, sign up fails
- [ ] if the passwords do not match, sign up fails

### As a user, I want to know what I did wrong when an attempted sign up fails in order to correct my mistakes with ease

- [ ] An error message is displayed to the user describing which information was incorrect

## Log out

### As a user, I want to be able to log out when I finish this session in order to protect my account

- [ ] When logged in, a Log out link/button should be visible from any screen
- [ ] When clicked, the user is logged out
- [ ] User is redirected to login page

## Authentication styling

### As a user, I would like to see the sign up and login forms styles in order to have a more pleasant user experience

- [ ] Sign up form is styled
- [ ] Login form is styled

# Teams

## Team Creation

### As a user, I'd like to CREATE teams in order to mix and match my favorite players and place them on the same team

- [ ] From any screen a user should see a "Make a team" button
- [ ] This button should direct to the team creation page
- [ ] When the form is filled out and the submit button clicked, a new team should be created
- [ ] The user should be redirected to the team detail page

## Team Creation error handling

### As a developer, I'd like to prevent users from creating teams with invalid or insufficient data

- [ ] If the user did not enter all necessary information, the team should not be created

### As a user, I want to know what I did wrong when an attempted team creation fails in order to correct my mistakes with ease

- [ ] The user should be notified as to which info must be corrected

### As a user, I'd like to READ my own and my friends' teams to compare our teams

- [ ] The home page should list the newest teams that were created
- [ ] When a team is clicked on, the user should be redirected to the team detail page

### As a user, I'd like to UPDATE my teams to switch my current players for different players

- [ ] On the team detail page, if the user owns this team, there should be an "Edit Team" button
- [ ] Clicking on this button should redirect the user to the edit team form with previously submitted data already in place and editable
- [ ] After editing the current data and pressing submit, the user should be redirected to the team detail page with the updated data displayed

## Edit Team error handling

### As a developer, I'd like to prevent users from editing teams to include invalid or insufficient data

- [ ] If the user did not enter all necessary information, the team should not be edited

### As a user, I want to know what I did wrong when an attempted team edit fails in order to correct my mistakes with ease

- [ ] The user should be notified as to which info must be corrected

### As a user, I'd like to DELETE my teams if I change my mind about them

- [ ] On the team detail page, if the user owns this team, there should be a "Delete Team" button
- [ ] Clicking on this button should redirect the user to a delete confirmation page that has a confirm button and a cancel button
- [ ] Clicking on the cancel button should redirect the user to the post detail page
- [ ] Clicking on the confirm button should delete the team
- [ ] The user should then be redirected to the team feed

## Teams styling

### As a user, I would like to see the team creation and update forms styled in order to have a more pleasant user experience

- [ ] Create form is styled
- [ ] Update form is styled

# Team Comments

## Team comment creation

### As a user, I'd like to CREATE team comments in order to express my thoughts about a particular team

- [ ] On every team detail page, there should be a comment box with a submit button
- [ ] When valid data is typed into the comment box and the submit button clicked, a new comment should be created and displayed on the screen

## Team comment create error handling

### As a developer, I'd like to prevent users from creating team comments that are too long

- [ ] If the user submitted a team comment that was too long, a new team comment should not be created

### As a user, I want to know what I did wrong when an attempted team comment creation fails in order to correct my mistakes with ease

- [ ] The user should be notified that the team comment was too long

## Team Comment Reading

### As a user, I'd like to READ my own and other users' team comments to see what users think about this team

- [ ] On every team detail page, there should be a comment section with users' comments

## Team Comment Updating

### As a user, I'd like to UPDATE my comments in order to correct errors or revise the wording

- [ ] On each of the user's team comments, there should be an edit button
- [ ] When this button is clicked, an edit comment form should be displayed with the current comment present in the input box ready to be edited
- [ ] When the submit button is clicked, the comment should be updated and visible on the user's screen

## Team comment edit error handling

### As a developer, I'd like to prevent users from submitting exceedingly long team comments edits

- [ ] If the user submitted an exceedingly long edit to team comment, the original team comment should not be updated

### As a user, I want to know what I did wrong when an attempted team comment edit fails in order to correct my mistakes with ease

- [ ] The user should be notified that the team comment edit was too long

## Team Comment Deletion

### As a user, I'd like to DELETE my team comments if I change my mind about commenting on a team

- [ ] On each team comment posted by a particular user, there should be a delete button
- [ ] When this button is clicked, the comment should be deleted and immediately disappear from view

## Team Comments styling

### As a user, I would like to see the team comment creation and update forms styled in order to have a more pleasant user experience

- [ ] Create form is styled
- [ ] Update form is styled

# Player Posts

## Player post creation

### As a user, I'd like to CREATE player posts in order to contribute to a particular athlete's posts

- [ ] On any page, there should be a "Make a post" button
- [ ] Clicking on this button should take me to the player post form
- [ ] When valid data is typed into the form and the submit button clicked, a new player post should be created
- [ ] The user should be redirected to the Player Post Detail page

## Player post creation error handling

### As a developer, I'd like to prevent users from creating player posts that contain invalid or insufficient data

- [ ] If the user's image url is invalid, a new player post should not be created
- [ ] If any fields are missing data, a new player post should not be created
- [ ] If the caption is too long, a new player post should not be created

### As a user, I want to know what I did wrong when an attempted player post creation fails in order to correct my mistakes with ease

- [ ] The user should be notified that the image url was invalid
- [ ] The user should be notified when the player post was missing data
- [ ] The user should be notified when the caption was too short

## Player Post Reading

### As a user, I'd like to READ already existent player posts in order to immerse myself in the world of my favorite athletes

- [ ] The should be a main post page upon which all posts display
- [ ] Every Player should have a profile page with all of his/her posts
- [ ] When a post is clicked on, the user should be redirected to the player post detail page
- [ ] Each post should have a link to the player profile

## Player Post Update

### As a user, I'd like to UPDATE my player posts to change the previously posted data if I please

- [ ] On each of the user's Player Posts' Detail pages, there should be an edit button
- [ ] Clicking this button should redirect the user to the Player Post Edit form
- [ ] The current Player Post data should be present in the input boxes ready to be edited
- [ ] When the form is filled out with valid data and the the submit button is clicked, the Player Post should be updated
- [ ] The user should be redirected to the Player Post Detail page with the updated data displayed

## Player Post Update Error Handling

### As a developer, I'd like to prevent users from editing player posts to contain invalid or insufficient data

- [ ] If the user's image url is invalid, the player post should not be updated
- [ ] If any fields are missing data, the player post should not be updated
- [ ] If the caption is too long, the player post should not be updated

### As a user, I want to know what I did wrong when an attempted player post update fails in order to correct my mistakes with ease

- [ ] The user should be notified that the image url was invalid
- [ ] The user should be notified when the edit form was missing required data
- [ ] The user should be notified when the caption was too short

## Player Post Deletion

### As a user, I'd like to DELETE my player posts if I change my mind about them

- [ ] On each of the user's Player Posts' Detail pages, there should be a delete button
- [ ] Clicking this button should redirect the user to the Player Post Deletion Confirmation form
- [ ] Pressing cancel should redirect the user back to the Play Post Detail page
- [ ] Pressing confirm should delete the Player Post
- [ ] The user should be redirected to the Player's Profile Page with the deleted Player Post no longer displayed

## Player Post styling

### As a user, I would like to see the player post creation and update forms styled in order to have a more pleasant user experience

- [ ] Create form is styled
- [ ] Update form is styled

# Player Post Comments

## Player Post Comment Create

### As a user, I'd like to CREATE post comments in order to express my thoughts about a particular player post

- [ ] On every post detail page, there should be a comment box with a submit button
- [ ] When valid data is typed into the comment box and the submit button clicked, a new comment should be created and displayed on the screen

## Player Post Comment Create Error Handling

### As a developer, I'd like to prevent users from creating Player Post comments that are too long

- [ ] If the user submitted a Player Post comment that was too long, a new Player Post comment should not be created

### As a user, I want to know what I did wrong when an attempted Player Post comment creation fails in order to correct my mistakes with ease

- [ ] The user should be notified that the Player Post comment was too long

## Player Post Comment Read

### As a user, I'd like to READ already existent comments about a particular Player Post to see what others think about this player post

- [ ] On every Player Post detail page, there should be a comment section with users' comments

## Player Post Comment Update

### As a user, I'd like to UPDATE my comments in order to correct errors or revise the wording

- [ ] On each of the user's Player Post comments, there should be an edit button
- [ ] When this button is clicked, an edit comment form should be displayed with the current comment present in the input box ready to be edited
- [ ] When the submit button is clicked, the comment should be updated and visible on the user's screen

## Team comment edit error handling

### As a developer, I'd like to prevent users from submitting exceedingly long Player Post comment edits

- [ ] If the user submitted an exceedingly long edit to Player Post comment, the original Player Post comment should not be updated

### As a user, I want to know what I did wrong when an attempted Player Post comment edit fails in order to correct my mistakes with ease

- [ ] The user should be notified that the Player Post comment edit was too long

## Player Post Comment Delete

### As a user, I'd like to DELETE my comments if I change my mind about commenting on a player post

- [ ] On each Player Post Comment posted by a particular user, there should be a delete button
- [ ] When this button is clicked, the comment should be deleted and immediately disappear from view

## Player Post Comment styling

### As a user, I would like to see the player post comment creation and update forms styled in order to have a more pleasant user experience

- [ ] Create form is styled
- [ ] Update form is styled

# Follows

## Follow Create

### As a user, I'd like to follow my friends in order that their teams populate my home feed (CREATE)

On every user's page other than the current user...

- [ ] If the current user does not follow this user, there should be a follow button
- [ ] When clicked, a new follow should be created
- [ ] The followed user's teams should show up on the current user's home feed

## Follow Delete

### As a user, I'd like to unfollow users whose teams I'd like to remove from my home feed (DELETE)

- [ ] If the current user follows this user, there should be an unfollow button 
- [ ] When clicked, the follow should be deleted
- [ ] The followed user's teams should disappear from the current user's home feed

## Follows styling

### As a user, I would like to see the follow buttons styled in order to have a more pleasant user experience

- [ ] Buttons are styled