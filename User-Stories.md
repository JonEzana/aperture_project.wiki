# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Photos

### Create Photo

* As a logged in user, I want to be able to post new photo.
  * When I'm on the `photos/new` page:
    * I can upload and post a new photo with a description and title.

### Viewing Photos

* As a logged out user, I will only be able to view a landing page with the following:
  * Background image
  * Demo User button, center-page
  * Nav-bar with login/signup options at the top

* As a logged in user, I want to view all photos, organized by popularity in decreasing order.
  * When I'm on the `/` page:
    * I can view all photos.

* As a logged in user, I want to be able to view a specific photo and its associated comments and total number of favorites.
  * When I'm on the `/photo/:id` page:
    * I can view the content of the photo, as well as the associated comments and number of favorites.

### Updating Photos

* As a logged in user, I want to be able to edit my photos by clicking an Edit button associated with the photo when I'm on my profile page/get all current user's photos page.
  * When I'm on the `/photos/photoId/edit` page:
    * I can click "Edit" to make permanent changes to photos I have posted.

### Deleting Photos

* As a logged in user, I want to be able to delete my photos by clicking a Delete button associated with the photo when I'm on my profile page/get all current user's photos page.
  * When I'm on the `/users/:userId` page:
    * I can click "Delete" to permanently delete a photo I have posted.

## Albums

### Create Album

* As a logged in user, I want to be able to post new album.
  * When I'm on the `albums/new` page:
    * I can upload and post a new album with a description and title.

### Viewing Albums

* As a logged in user, I want to view all albums.
  * When I'm on the `/users/:userId/albums/` page:
    * I can view all albums.

* As a logged in user, I want to be able to view a specific album.
  * When I'm on the `users/:userId/albums/:albumId` page:
    * I can view the content of the album.

### Updating Albums

* As a logged in user, I want to be able to edit my own albums by clicking an Edit button associated with the album when I'm on my albums page.
  * When I'm on the `/users/:userId/albums` page (and the userId matches my id):
    * I can click "Edit" to make permanent changes to photos I have posted.
    * I will then be redirected to the `/albums/:albumId/edit`

### Deleting Albums

* As a logged in user, I want to be able to delete my albums by clicking a Delete button associated with the album when I'm on my album's page.
  * When I'm on the `/users/:userId/albums` page (and the userId matches my id):
    * I can click "Delete" to permanently delete an album I have posted.

## Comments

### Create A Comment

* As a logged in user, I want to be able to post a new comment.
  * When I'm on the `/photos/:photoId` page:
    * I can upload and post a new comment.

### Viewing Comments

* As a logged in user, I want to view all comments on all photos, in reverse chronological order.
  * When I'm on the `/photos/:photoId` page:
    * I can view all comments.

### Deleting Comments

* As a logged in user, I want to be able to delete my comments by clicking a Delete button associated with the comment when I'm on the associated photo detail's page.
  * When I'm on the `/photos/:photoId` page, and the comment's userId matches my id:
    * I can click "Delete" to permanently delete a comment I have posted.

## Favorites

### Create Favorites

* As a logged in user, I want to be able to add a favorite to an image. This image is then added to my "Favorites".
  * When I'm on the `/photos/:photoId` or the `/` page:
    * I can favorite the photo and have that photo added to my "Favorites" collection.

### Viewing Favorites

* As a logged in user, I want to all my favorited photos.
  * When I'm on the `/users/:userId/favorited/` page:
    * I can view all the user's favorited photos.

### Delete Favorites

* As a logged in user, I want to be able to unfavorite a photo (which will update my favorites collection) by clicking an icon associated with the photo when I'm on `/`, `/photos/:photoId`, or `/users/:userId/favorites` page.
  * When I'm on any of the three pages above, I can click an icon to unfavorite the photo. A new icon will render reflecting this change.
