# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Reviews
* A logged in user may post a new review, edit one of their own reviews, removing it from the list of visible reviews without causing a refresh/redirect.
    * `POST /restaurant/:id/reviews`
    * `DELETE /restaurant/:id/reviews/:id`
    * `PUT /restaurant/:id/reviews/:id`


## Menu Items
* A logged in owner user may post new restaurant menu listing, edit one of their restaurant listings, removing it from the list of menu items on their own restaurant page without causing a refresh/redirect.
    * `POST /restaurant/:id/menuitems`
    * `DELETE /restaurant/:id/menuitems/:id`
    * `PUT /restaurant/:id/menuitems/:id`