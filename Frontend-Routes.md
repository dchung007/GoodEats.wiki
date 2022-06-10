## /sign-in
### Log in page
#### This page displays a log in form.
* GET /sign-in
* POST /sign-in

## /register
### Register page
#### This page displays a register form.
* GET /register
* POST /register

## /
### Home page
#### This page displays the home page with a list of 5 (add more if time permits) restaurants and a button to take you to the restaurants page, where all restaurants are listed, as well as a navigation bar with login/register or logout buttons. 
* GET /

## /restaurants
### Restaurants page
#### This page displays all the restaurants that the site has stored, as well as a navigation bar with login/signup or logout buttons. Each restaurant has a link that will take the user to that specific restaurant's page if clicked.
* GET /restaurants

## /restaurants/:id(\\d+)
### Restaurant page
#### This page displays a specific restaurant's menu-items and reviews, as well as a navigation bar with login/signup or logout buttons. There should be a few reviews and menu items showing on the page. There should also be two buttons, one for reviews and one for menu items, that will take the user to those pages, which display lists of either all reviews or all menu items.
* GET /restaurants/:id(\\d+)

## /reviews
### Reviews page
#### This page displays all the reviews for the specific restaurant chosen, as well as a navigation bar with login/signup or logout buttons. If the user is logged in, then there should be an add button that takes the user to a reviews form page where they can create a new review, and a delete button only next to reviews that the user has posted. There should also only be edit buttons next to reviews that only the user posted. These edit buttons will take the user to the review forms page with the fields repopulated with the current review information.
* GET /reviews
* DELETE /reviews/:id
* POST /reviews/new

## /reviews/:id/edit
### Edit Reviews page
####  This page displays the form to edit a review. Users can only edit reviews they themselves have posted.
* PUT /reviews/:id/edit


## /menu-items
### Menu items page
#### This page displays all the menu items for the specific restaurant chosen, as well as a navigation bar with login/signup or logout buttons. If the user is logged in and the owner of the specific restaurant, then there should be an add button that allows the owner to create a new menu item, and a delete button next to all menu items that works dynamically(again, only if the user is an owner). There should also only be edit buttons next to each menu item if the user is an owner. These edit buttons will open a form dynamically with the fields repopulated with the current menu item information.
* GET /menu-items
* POST /menu-items
* PUT /menu-items
* DELETE /menu-items/:id

## /menu-items/:id(\\d+)
### Edit Menu Items page
#### This page displays the form to edit a menu item. Only owners of that specific restaurant can edit menu items.
* PATCH/PUT /menu-items/:id(\\d+)