# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Comments
A logged in user may edit/delete one of their own Comments without causing a refresh/redirect.
* POST /question/:id/answer/:id/comment
* DELETE /question/:id/answer/:id/comment/id
* PUT /question/:id/answer/:id/comment/id

## Answers
A logged in user may edit/delete one of their own Answers without causing a refresh/redirect.
* POST /question/:id/answer
* PUT /question/:id/answer/:id
* DELETE /question/:id/answer/:id

## Likes
A logged in user may like or delete one of their likes without causing a refresh/redirect.
* POST /question/:id/answer/:id/like
* DELETE /question/:id/answer/:id/like