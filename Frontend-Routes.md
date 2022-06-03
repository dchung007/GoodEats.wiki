## /login
### Log in page
#### This page displays a log in form.
* GET /login
* POST /login

## /register
### Register page
#### This page displays a register form.
* GET /register
* POST /register

## /
### Home page
#### This page displays the home page with a list of 5 (add more if time permits) restaurants and a button to take you to the restaurants page, where all restaurants are listed, as well as a navigation bar with login/register or logout buttons. 
* GET /home

## /restaurants
### Restaurants page
#### This page displays all the restaurants that the site has stored, as well as a navigation bar with login/signup or logout buttons. Each restaurant has a link that will take the user to that specific restaurant's page if clicked.
* GET /restaurants

## /restaurants/:id
### Specific restaurant page
#### This page displays the restaurant's menu-items and reviews, as well as a navigation bar with login/signup or logout buttons. There should be a few reviews and menu items showing on the page. There should also be two buttons, one for reviews and one for menu items, that will take the user to those pages, which display lists of either all reviews or all menu items.
* GET /restaurants/:id

## /reviews
### Reviews page
#### This page displays all the reviews for the specific restaurant chosen. If the user is logged in, then there should be an add button that takes the user to a reviews form page where they can create a new review, and a delete button that allows the user to delete only reviews they have posted. There should also be an edit button that will take the user to the review forms page with the fields repopulated with the current review information.
* GET /reviews
* DELETE /reviews/:id

## /reviews/:id/edit
### Edit Reviews
####  This page displays the edu
* PATCH/PUT /reviews/:id
