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
Logged in users can post a Question, Like and Comment on the Answers on this page.

GET /
POST /questions/:id/
DELETE /fauxtweets/:id/fauxlikes

/questions
This page displays a form with which a logged in user can craft a new FauxTweet, as well as a navigation bar with login/signup or logout buttons.

POST /fauxtweets
/fauxtweets/:id
This page displays individual FauxTweets with associated FauxComments and FauxLikes, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the FauxTweet, this page also displays an update and delete button. Logged in users can FauxLike the FauxTweet and FauxComments on this page, and can post FauxComments. The logged in owners of those FauxComments can update or delete them.

GET /fauxtweets/:id
POST /fauxtweets/:id/fauxlikes
DELETE /fauxtweets/:id/fauxlikes
POST /fauxtweets/:id/fauxcomments
DELETE /fauxtweets/:id/fauxcomments