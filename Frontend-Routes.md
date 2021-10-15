# User-facing routes 

## `/login`
This page displays a log in form
* GET /login
* POST /login

## `/signup`
This page displays a signup form.
* GET /signup
* POST /signup

## `/` Homepage
This page displays ten most recent Questions and their Answers, as well as a navigation bar with search, login/signup or logout buttons. 
Logged in users can post a Question on this page.
* GET /
* POST /questions/new

## `/user/:id`
This page displays content related to a specific user. Like biography and most recent Questions and Answers submitted them. 
* GET /user/:id

## `/questions/:id`
This page displays individual Answers for the questions with associated Comments and Likes. This page also displays a box in which a logged in user can post a new Answer, as well as a navigation bar with search, login/signup or logout buttons. If the logged in user owns the question/answer/comment, this page displays an update and delete button. 
* GET /questions/:id
* DELETE /questions/:id
* PUT /questions/:id
* POST /question/:id/answer
* DELETE /question/:id/answer/:id
* PUT /question/:id/answer/:id
* POST /question/:id/answer/:id/comment
* DELETE /question/:id/answer/:id/comment/id
* PUT /question/:id/answer/:id/comment/id
* POST /question/:id/answer/:id/like
* DELETE /question/:id/answer/:id/like


## `/search`
This page displays most popular answers for the search text.
* GET /search
* POST /search
