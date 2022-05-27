
![Pixtagram-3](https://user-images.githubusercontent.com/95192801/170726904-28607698-96c4-43ae-862e-0369c5db919b.png)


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





