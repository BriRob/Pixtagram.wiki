![Screen Shot 2022-05-25 at 16 15 49](https://user-images.githubusercontent.com/95192801/170368644-a4c5b154-66de-454a-88c4-89efcb47b81b.png)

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





