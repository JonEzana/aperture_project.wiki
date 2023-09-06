# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my first name, last name, email, username, preferred password, and profile picture on a clearly laid out form.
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

## Stories

### Create Story

* As a logged in user, I want to be able to post new story.
  * When I'm on the `new-story` page:
    * I can post a new story with a title, body, and optional photo(s).

### Viewing Stories

* As a logged out user, I will only be able to view a splash page with the following:
  * Nav-bar with login/signup options at the top
  * Background image
  * Trending stories


* As a logged in user, I want to view all stories, organized by popularity in decreasing order.
  * When I'm on the `/` page:
    * I can view all stories.

  * When I'm on the `/?tag=x` page:
    * I can view all stories pertaining to x.

* As a logged in user, I want to be able to view a specific story and its associated comments and total number of snaps.
  * When I'm on the `/@${username}/${story.title}` page:
    * I can view the content of the story, as well as the associated comments and number of snaps.

### Updating Stories

* As a logged in user, I want to be able to edit my stories by clicking an Edit button associated with the story when I'm on my profile page/get all current user's stories page.
  * When I'm on the `/me/:postId/edit` page:
    * I can click "Edit" to make permanent changes to stories I have posted.

### Deleting Stories

* As a logged in user, I want to be able to delete my stories by clicking a Delete button associated with the story when I'm on my profile page/get all current user's stories page.
  * When I'm on the `/@${username}` page:
    * I can click "Delete" to permanently delete a story I have posted.

## Comments

### Create A Comment

* As a logged in user, I want to be able to post a new comment.
  * When I'm on the `/@${username}/${story.title}` page:
    * I can upload and post a new comment.

### Viewing Comments

* As a logged in user, I want to view all comments on all stories, in reverse chronological order.
  * When I'm on the `/@${username}/${story.title}` page:
    * I can view all comments.

## Updating Comments

* As a logged in user, I want to be able to update my comments by clicking an Edit this Response button associated with the comment when I'm on the associated story's page.
  * When I'm on the `/@${username}/${story.title}` page, and the comment's userId matches my id:
    * I can click "Edit this Response" to update a comment I have posted.

### Deleting Comments

* As a logged in user, I want to be able to delete my comments by clicking a Delete button associated with the comment when I'm on the associated story's page.
  * When I'm on the `/@${username}/${story.title}` page, and the comment's userId matches my id:
    * I can click "Delete" to permanently delete a comment I have posted.


## Snaps

### Create Snaps

* As a logged in user, I want to be able to add a snap to story. This image is then added to my "Snapped" collection.
  * When I'm on the `/@${username}/${story.title} or the `/` page:
    * I can snap add a snap to a story and have that story added to my "Snapped" collection.

### Viewing Snaps

* As a logged in user, I want to view all my snapped stories.
  * When I'm on the `/users/:userId/favorited/` page:
    * I can view all the user's favorited photos.

### Delete Snaps

* As a logged in user, I want to be able to remove a snap from a story (which will update my snapped collection) by clicking an icon associated with the story when I'm on `/`, `/@${username}/${story.title}, or `/@${username}/lists` page.
  * When I'm on any of the three pages above, I can click an icon to remove the story from my snapped collection. A new icon will render reflecting this change.
