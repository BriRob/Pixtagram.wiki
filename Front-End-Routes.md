# Splash Page
## GET "/"
* check for session cookies 
* if not logged in, display the login form
* if the user is logged-in display the feed

# User Profile
## GET "/users/:userId"
* check the database for a username that is unique

# User EDIT/VIEW Profile
## GET/POST "/users/:userId/edit"
* displays a form to edit user profile

# Viewing a Post
## GET "/posts/:id"
* Will show a separate page with an image and a caption and its likes and comments

