# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Reviews
* A logged in user may delete one of their own reviews, removing it from the list of visible reviews without causing a refresh/redirect.
    * `DELETE /restaurant/:id/reviews/:id(\\d+)`


## Menu Items
* A logged in owner user may edit existing restaurant menu listings on their own restaurant page without causing a refresh/redirect.
    * `PUT /restaurant/:id(\\d+)/menu-items/:id(\\d+)`
* A logged in owner user may delete existing restaurant menu listing on their own restaurant page without causing a refresh/redirect.
    * `DELETE /restaurant/:id(\\d+)/menu-items/:id(\\d+)`