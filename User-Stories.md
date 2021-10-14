# DIYDuck

## Sign-Up
As an user unregistered or unauthorized I want to be able to create an account via a sign-up form
  * When I'm on the `/signup` page 
    * I would like to have a clean, easily readable form to enter username, email, password, confirm password and a submit button
    * I would like the website to log me in upon successful submission of the form
      because I want to access the websites question/answer database
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Log-in
As a registered user I want to be able to login via the log-in page
* When on the `/login` page, I would like to be able to enter my email or username and password
  * I would like to be logged into my person account upon successful completion of the login form
    because I want to access the website question/answer database and my personal account
* When I enter invalid data on the log-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

## Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me *to visit the site as a guest without signing up or logging in.
* When I'm on either the `/signup` or `/login` pages:
  * I can click on a Demo User button to log me in and allow me access as a normal user.
  * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log-Out
As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
* While on any page of the site:
  * I can log out of my account and be redirected to `/` page displaying recent questions and answers.
  * So that I can easily log out to keep my information secure.

## Create Questions
As a logged in user, I want to be able to post a new Question
* When I'm on the `/questions/new` page:
  * I can write and submit a new Question.
  * So that I can get answers on how to do my project. 

## Create Answers
As a logged in user, I want to be able to post Answers for an existing question.
* When I'm on the `/questions/:id` page:
  * I can write and submit a new Answer.
  * So that I can give answers to other user’s questions. 

## Viewing Questions and Answers
As a logged in or logged out user, I want to be able to view a selection of the most recent Questions and Answers.
* When I'm on the `/` page:
  * I can view the ten most recently posted Questions and Answers.
  * So that I can read and comment or even post a new answer.

As a logged in or logged out user, I want to be able to view all questions and answers by User name.
* When I'm on the `/user/:id` page 
  * I can view all the questions and answers by a specific User.

As a logged in or logged out user, I want to be able to view a specific Question and its associated Answers, Comments and Likes.
* When I'm on the `/questions/:id` page:
  * I can view the content of the Question, as well as the associated Answers, Comments and Likes.
  * So that I can read and add my own answers/comments/likes.

## Updating Questions and Answers
As a logged in user, I want to be able to edit my Questions/Answers by clicking an Edit button associated with the Question/Answer.
  * When I'm on the `/questions/:id` pages:
    * I can click "Edit" to make permanent changes to Questions/Answers I have posted.
    * So that I can easily update.

## Deleting Questions and Answers
As a logged in user, I want to be able to delete my questions and answers by clicking a Delete button associated with the questions and answers.
* When I'm on the `/questions/:id` page:
  * I can click "Delete" to permanently delete a Question or Answer I have posted.
  * So that I have an option to easily remove it.

## Search for a Question
As a logged in or logged out user, I want to be able to Search my questions by using the search feature.
* When I'm on any page the search functionality will be visible in the top nav bar.  
  * I can click in the search field, type and submit my "search text" will be redirected to `/search?q=search%20text` page .
  * So that I can easily read the popular answers. 