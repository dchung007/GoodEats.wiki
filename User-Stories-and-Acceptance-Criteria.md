# User Stories

## Users

**General Access**
* As an unregistered and unauthorized user, I want to be able to browse and search for restaurants. I also want to be able to view menu items for specific restaurants. 
   * When I'm on the '/' page:
        * I would like the option to register on GoodEats via a 'Register' link.
   * When I'm on the '/restaurant/:id' page:
        * I would like to be able to browse the restaurant's menu- 
          items.

**Register**
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the '/register' page:
         * I would like to enter my username and password on the form.
         * I would like to have a role selection menu on the page. If I do not have a restaurant, I would like to have the option of "I do not own a restaurant" to declare my role; otherwise I would be able to select what restaurant I own.
         * If I do not own a restaurant, I would like GoodEats to log me in upon successful completion of the registration form. Once I register, I would be able to access all functions (excluding owner privileges) to GoodEats. 
         * If I own a restaurant and would like to get an owner account, I would like to choose what restaurant I own and register as the owner. Once I register, I would be able to have all owner privileges on GoodEats.
    * If I enter invalid data on the registration form:
         * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

**Log in**
**General User Login**
* As a registered and unauthorized user, I want to be able to log in to the website as a general user via a log-in form.
    * When I click on 'Login As User' on '/login' page
         * I would like to be able to enter my username and password on a form.
         * I would like the website to log me in upon successful completion of the log-in form. Once logged in, I would like full access (excluding owner privileges) to GoodEats.

**Owner User Login**
* As a registered and unauthorized user, I want to be able to log in to the website as a restaurant owner via a log-in form.
    * When I click on 'Login As Owner' on '/login' page
         * I would like to be able to enter my username and password on a form.
         * I would like the website to log me in upon successful completion of the log-in form. Once logged in, I would like full owner privileges to GoodEats.
    * When I enter invalid data on the log-in form:
         * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

**Demo User**
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the '/register' and '/login' pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the '/register' or '/login' pages:
         * I can click on a Demo User button to log me in and allow me access as an owner user. So that I can test the site's features and functionality without needing to stop and enter credentials.

**Log Out**
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    *  While on any page of the site:
          * I can log out of my account and be redirected to the home page '/' that displays restaurants and the ability to search for specific restaurants via their name.
          * Once I log out, I want to keep my information secure.

## Reviews

**Create Reviews**
* As a logged in user, I want to be able to post reviews under specific restaurants.
    * When I'm on the '/restaurant/:id/reviews/new' page:
          * I can write and submit a new review, where I can share my thoughts and opinions about the restaurant. 

**Viewing Reviews**
* As a logged in user, I want to be able to view reviews for restaurants. 
    * When I'm on the '/restaurant/:id/reviews' page:
          * I can read all reviews for a specific restaurant, so that I can learn about other people's opinions on the restaurant.

**Updating Reviews**
* As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the review anywhere that review appears.
    * When I'm on the '/restaurant/:id/reviews' or the '/restaurant/:id/reviews/:id page:
          * I can click "Edit" to make permanent changes to reviews I have posted. So that I can fix any errors/typos I made in my review.

**Deleting Reviews**
* As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the review anywhere that review appears.
    * When I'm on the '/restaurant/:id/reviews' or the '/restaurant/:id/reviews/:id page:
         * I can click "Delete" to permanently delete a review I have posted if I don't want it publicly viewed anymore.

## Menu Items

**Create Menu Items**
* As a logged in user with owner authorization, I want to be able to post new menu items for my restaurant.
    * When I'm on the '/restaurant/:id/menuitems' page:
         * I can click "New Menu Item" and add a new menu item using a form.
         * I can choose to submit the form or cancel the submission.

**Edit Menu Items**
* As a logged in user with owner authorization, I want to be able to edit existing menu items for my restaurant.
    * When I'm on the '/restaurant/:id/menuitems/:id' page:
         * I can click on "Edit Item" and edit the existing menu item listing using a form that was prepopulated with existing information.
         * I can choose to submit the changes or cancel the submission.

**Delete Menu Items**
* As a logged in user with owner authorization, I want to be able to delete existing menu items for my restaurant.
    * When I'm on the '/restaurant/:id/menuitems/:id' page:
         * I can click on "Delete Item" and delete the existing menu item.
         * I can avoid accidental deletion with an extra confirmation dialog.

**Read Menu Items**
* As an unregistered and unauthorized user, I want to see see the menu items and details for the restaurant.
    * When I'm on the 'restaurant/:id/menuitems' page:
         * I can see the listing of all the menu items the restaurant has listed.

