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
#### This page displays the restaurant's menu-items and reviews, as well as a navigation bar with login/signup or logout buttons. If the user is logged in, then there should be add/delete buttons to create reviews for the restaurant/ delete them if the user posted any. If the user is the owner of said restaurant, there should