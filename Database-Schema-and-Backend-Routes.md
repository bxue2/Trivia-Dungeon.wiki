# DB Schema

![Db scheme](https://github.com/bxue2/Trivia-Dungeon/blob/main/wiki/db_schema_v1.png?raw=true)

# Backend API Routes

***
## User
***
* **Sign up:** Create a new account.
  + `POST /api/users` 

* **Login:** Lets a user login to an existing account.
  + `POST /api/session`

* **Logout:** Let's a user logout of their account.
  + `DELETE /api/session` 

* **Restore Session:** Keeps user logged in to their account.
  + `GET /api/session`
***
***
## Questions
***
* **Create:** Create a new question
  + `POST /api/questions` 

* **Get:** Get a specific question
  + `POST /api/questions/:id`

* **Edit:** Edits an existing question
  + `PUT /api/questions/:id` 

* **Delete:** Deletes a question
  + `DELETE /api/questions/:id`
***
***
## Sets
***
* **Create:** Create a new set
  + `POST /api/sets` 

* **Get:** Get a specific set
  + `POST /api/sets/:id`

* **Edit:** Edits an existing set
  + `PUT /api/sets/:id` 

* **Delete:** Deletes a set
  + `DELETE /api/sets/:id`
***
***
## Comments (for questions)
***
* **Create:** Create a new comment
  + `POST /api/comments` 

* **Get:** Get all comments for a question
  + `POST /api/comments/:questionid`

* **Edit:** Edits a comment
  + `PUT /api/comments/:id` 

* **Delete:** Deletes a comment
  + `DELETE /api/comments/:id`
***
***
## Categories (read-only)
***
* **Get:** Get list of categories
  + `GET /api/categories` 