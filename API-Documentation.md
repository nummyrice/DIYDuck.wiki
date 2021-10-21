# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Comments
A logged in user may edit/delete one of their own Comments without causing a refresh/redirect.
* POST /comment/:answerid
* DELETE /comment/id
* PUT /comment/id

## Answers
A logged in user may edit/delete one of their own Answers without causing a refresh/redirect.
* POST /answer/:questionid
* PUT /answer/:id
* DELETE /answer/:id

## Likes
A logged in user may like or delete one of their likes without causing a refresh/redirect.
* POST /answer/:id/like
* DELETE /answer/:id/like

## Categories/Tags
A user can select a category to get all questions with that specific category tag
* GET /category/:id