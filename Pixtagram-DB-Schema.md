
![Pixtagram-5](https://user-images.githubusercontent.com/95192801/170734817-608dbc54-7110-4511-9372-e0e5a5bf1422.png)




# DB Associations

### Users Table

* Users has many posts.
* Users has many comments.
* Users has many likes.


### Posts Table

* A post belongs to a single user.
* A post has many likes.
* A post has many comments.

### Comments Table

* A comment belongs to one user.
* A comment belongs to one post.

### Likes Table

* A like belongs to one user.
* A like belongs to one post.





