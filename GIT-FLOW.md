# Git Flow

## Pull From a Teammates Branch:
- They have to add and commit changes first
- Make a new Branch with  `git checkout -b <name of your branch>`
- Pull INTO YOUR NEW BRANCH with `git pull origin <teammate's branch name>`



## Creating a new "main"
pixtagram will work as our "main" without altering the real main. Team members should pull from pixtagram and merge pixtagram into their working branches using the following commands:

1. update pixtagram branch on changes using:
- `git checkout pixtagram`
- `git pull`

2. update user working branch using:
- `git checkout <name of branch you want to work on>`
- `git merge pixtagram`

3. when updating your branch to pixtagram use these commands:
- `git add .`
- `git commit -m "insert your detailed comment here"`
- `git push`

4. on GitHub use a pull request for your updated branch to pixtagram:
- click pull requests
- click request pull next to your branch that was recently pushed
- on the top left, change "main" to "pixtagram"
- add details on what you changed
- request a pull
- other team members will review the pull request and commit the merge to pixtagram
- team members should update their version of pixtagram branch using step 1
repeat steps 1-4 as needed


5. Updating the real main+ heroku
- once all team members are satisfied with the current state of "pixtagram" branch, create a pull request from pixtagram to main
- add detailed notes
- review and merge
- check heroku for updates
- do not delete the pixtagram branch!!!
- all team members should redo step 1 

6. happy coding :D
