# Branching Strategy
A branch is created for each user story with some exception for user story that share substantial portion of code or logic. <br>
Apiary documentation and postman tests are sometimes committed on the default branch because they are written and synchronized between us with third party software and on each commit feature from different user story can be involved.

The repository had the following branch:
* `main` - the default branch
* `v1` - Version 1 of the application
* `authentication` - feature for user login and singup
* `user` - feature to handle user information
* `collection` - feature to handle collections and words
* `share` - feature to share collections between users
* `study` - feature to handle training, learning and tests
* `stats` - feature to generate user statistics
* `classes` - feature to allow user to create classes
* `classes-stats` - feature to generate class statistics