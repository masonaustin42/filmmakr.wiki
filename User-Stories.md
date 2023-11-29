# User Stories

## Users

### Sign Up
* I want to create an account to upload my film to a gallery
* When I am on any page:
   * I can click the signup button on the nav bar to display the signup pop up
   * I can enter my email address, a username and password, and my first and last name to create an account
      * After entering successful data, I will be logged in
   * When I enter invalid data in the sign up form:
      * The elements of the form containing invalid data will be highlighted and an error message will display showing what data needs to change
      * The elements will update as I type, not only when the form is submitted

### Log In
* I want to log into the site after I have created an account
* When I am on any page:
   * I can click the login button on the nav bar to display the login pop up
   * I can enter my email or username and my password to log in
   * When I enter invalid data in the log in form:
      * The elements of the form containing invalid data will be highlighted and an error message will display showing what data needs to change
      * The elements will update as I type, not only when the form is submitted

### Logout
* I want a logout button accessible on the nav bar
* Upon logout I should be redirected to the home page

### Demo User
* I would like access to a demo user account by clicking the button on the login pop up labelled "Log in as Demo User"
* The demo user should be able to access all features of the site for testing

## Galleries (Feature 1: CRUD)

### View Gallery
* I should be able to view a gallery by navigating to the correct page, or by finding it from a user's profile page (if the gallery is public).
* If the gallery is password protected, I should need to input the password to access the gallery before viewing it

### Create Gallery
* As a logged in user, I should be able to access the `/new` page
* This page has a form to create a new Gallery
* Form errors will be highlighted and error messages will be displayed 

### Update Gallery
* As the owner of an existing gallery, I should be able to change data in a gallery by clicking the edit button on the gallery page.
* I will be redirected to `/userId/galleryId/edit`, where the same form for gallery creation is shown with the current gallery's values pre-populating the form
* Form errors will be highlighted and error messages will be displayed 

### Delete Gallery
* As the owner of an existing gallery, I should be able to delete the gallery by clicking the delete button on the gallery page.
* There will be a conformation window pop up to confirm if I really want to delete the item


## Gallery Items (Feature 2: CRUD)

### View Gallery Items
* Gallery Items will be displayed below the main Film on a gallery page

### Create Gallery Items
* As the owner of an existing gallery, I can add other gallery items by clicking the "Add Items" button on the gallery page.
* This will display a modal with the form to add any items

### Update Gallery Items
* As the owner of an existing gallery with items, I should be able to click the "edit" button on any item to access a modal to change any item data

### Delete Gallery Items
* As the owner of an existing gallery with items, I should be able to click the "delete" button on any item to remove the item
* There will be a conformation window pop up to confirm if I really want to delete the item