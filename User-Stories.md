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

As a current, logged-in user...

* C: I'd like to create teams in order to mix and match my favorite players and place them on the same team
* R: I'd like to read my friends' posts to compare their teams to my own
* U: I'd like to update my teams to switch my current players for different players
* D: I'd like to delete my teams if I change my mind about them

# Team Comments

As a current, logged-in user...

* C: I'd like to post comments in order to express my thoughts about a particular team
* R: I'd like to read other users' comments about a particular team to see what they think about this team
* U: I'd like to update my comments in order to correct errors or revise the wording
* D: I'd like to delete my comments if I change my mind about commenting on a team

# Player Posts

As a current, logged-in user...

* C: I'd like to make player posts in order to contribute to a particular athlete's posts
* R: I'd like to see already existent player posts in order to immerse myself in the world of my favorite athletes
* U: I'd like to update my player posts to change the previously posted data if I please
* D: I'd like to delete my player posts if I change my mind about them

# Post Comments

As a current, logged-in user...

* C: I'd like to post comments in order to express my thoughts about a particular player post
* R: I'd like to read already existent comments about a particular player post to see what others think about this player post
* U: I'd like to update my comments in order to correct errors or revise the wording
* D: I'd like to delete my comments if I change my mind about commenting on a player post

# Follows

As a current, logged-in user...

* C: I'd like to follow my friends in order that their teams populate my home feed
* R: I'd like to see who I follow and also who is following whom
* D: I'd like to unfollow users whose teams I'd like to remove from my home feed