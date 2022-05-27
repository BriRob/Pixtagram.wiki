
![Pixtagram-4](https://user-images.githubusercontent.com/95192801/170734690-0fb042cd-8b29-4966-982b-c3e3df42e8ec.png)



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





