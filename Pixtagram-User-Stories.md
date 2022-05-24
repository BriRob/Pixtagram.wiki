[CREATE](./user-stories#create)
[READ](./user-stories#read)
[UPDATE](./user-stories#update)
[DELETE](./user-stories#delete)

# CREATE

## As an unauthorized user, I want to be able to sign up for Pixtagram via a signup form, so that I can access this website.
### _(creating a profile)_
* User should fill out a form with email, Full name, desired username, and desired password.
* User should not be able to reuse emails or usernames.
* User may not leave any of these fields blank
* User name must be alphabetical characters and can contain some numeric characters. SPECIAL SYMBOLS (*,!,$,&, etc.) are not allowed.

### **Acceptance Criteria**

* Home page contains the form to sign in, and a link leading to the create an account form
* Link on homepage that redirects user to form
* Form will validate email, username, and password before creation
* if Form is accepted, redirects them to main post feed
* User can access their information and profile via the User Profile Tab (with proper credentials)
* User is now able to sign in and view posts/comments/likes

## As a logged-in user, I want to be able to make a post with a picture and optional caption so I can share with family and friends.
### _(Making a Post)_ 
### Acceptance Criteria

* User sees a modal appear that allows them to select a file image to post and then press next to add a caption and then a 'Share' button posts the post and shows the new picture at the top of the feed
* If user decides not to share the post then an alert appears asking to confirm the discard or cancel the discard.
* User can preview their post before submitting it.

## As a logged-in user, I want to be able to add a comment to another user's post, or on your own post/s.
### _(Posting a comment to existing post/s)_
* All Posts have an 'Add comment' input field, wether it is on the main feed of all posts or on the individual post.
* Comment doesn't allow empty comment fields, 'post' comment button appears greyed out until a comment is added in input field.
* Body of answer must have a minimum of 1 characters and does not allow posting of comments over 255 characters. 
* Comments will be shown under each post, with a maximum of 2 comments shown as a preview, and a button saying 'view all # comments' that shows all comments

## As a logged-in user, I want to be able to Like Posts so I can ensure other users feel warm and fuzzy.
### _(Likes on Posts)_
* Logged-in users will be able to add 1 'LIKE' by clicking on the not-filled-in-heart icon next to the pertaining post.
* Logged-in users will be able to remove a previously liked post by clicking on the filled-in-heart icon next to the pertaining post.
* Total Likes on posts are visible to all users

# READ

## As a user, I want to be able to access user profiles, including my own, so I can see the posts they've made to the site.
### _(reading users' profile/s)_
* I am able to click on a user's username on any post or comment in order to access their profile page.
* I am able to view their posts and profile in separate route
* I am able to see a single user's profile pic, username, full-name, post count, follower count, following count, choose to follow the user(or access settings on my own profile), view the user bio, view all posts made by the user.

## As a user, I want to be able to see all the comments on a particular post so that I can see what others think.
### _(reading comments)_
* I am able to view comments on a post, including the username of the user that commented.
* I am able to see how many comments any given post has. 
* I am able to see the how long ago the comment was made

### _(reading posts)_
* I am able to view all posts on my main feed for users I follow
* I am able to click user profiles I don't follow so that I can see their posts 
* I am able to see how long ago the post was made.

### _(reading likes)_
* I am able to see the likes of the post when I see all posts, or click on a particular post.

# UPDATE
## As an authorized user I may want to edit my post/user profile.

### _(updating post)_
* I am able to edit the caption to a post I made.
* An 'Edit Post' button appears that reveals an input field to add/edit a caption to an existing post

### _(updating user profile)_ 
* I am able to edit my own user profile details (bio, profile picture, full-name)


### DELETE
## As an authorized user I may want to delete posts/comments/likes that I have already made. I can not delete those made by other users.

### _(deleting posts)_
* I am able to delete a post I have made in the past.
* I receive a confirmation prompt before the delete is completed, in order to verify I am sure I want to delete the post.
* All likes and comments made by other uses will also be deleted once the main post is deleted.
* This process can not be undone

### _(deleting comments)_
* I am able to delete a comment I have added to an existing post
* Deleting a comment will alter the total count of comments made on the post, but will not alter the original post's contents.
* This action can not be undone.

### _(deleting likes)_
* I am able to delete a previous like by clicking on it again.
* A confirmation is not provided when I click it
* I am able to see the total likes on the post decrease
* I am not able to delete the likes other users have added

### _(deleting account)_
* I am able to delete my account.
* I receive a confirmation before this action is completed.
* Deleting my profile will delete all posts I have made, all comments made on all those posts, all likes made on all those posts, and will remove my profile from the following/followers of others.
