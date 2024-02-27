# Users
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
        * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.
## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the `/login` page:
        * I would like to be able to enter my email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the log-in form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-in form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.
## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the `/signup` or `/login` pages:
        * I can click on a Demo User button to log me in and allow me access as a normal user.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.
## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to a page displaying Tracks.
            * So that I can easily log out to keep my information secure.

# Connections
* Connections games are based on the British game show Only Connect and the NYT Connections games.

## Viewing Connections Games
* As any signed-in or unauthorized user, I want to be see any existing Connections games
    * While on the `/connections` index page:
        * I can view titles and links to all created Connections games.
    * While on the `/connections/:connections_id` details page:
        * I can see and play the Connections game itself

## Creating Connections Games
* As a signed-in user, I want to be able to create my own Connections games.
    * While on the `/connections/new` page:
        * I can create and submit a new Connections game

## Updating Connections Games
* As a signed-in user, I want to be able to update my existing Connections games.
* On the `/connections/:connections_id` details page for a Connections game I own, I can click a button to be directed to the update page.
    * While on the `/connections/:connections_id/update` page:
        * I can see a Connections form with fields pre-populated
            * So that I can easily make changes without need to re-create the game.

## Deleting Connections Games
* As a signed-in user, I want to be able to delete my existing Connections games.
* On the `/connections/:connections_id` details page for a Connections game I own, I can click a button to recieve a delete confirmation.
    * When I confirm the delete, I want to permanently delete a Connections game I have posted.

# Comments
## Viewing comments
* As any signed-in or unauthorized user, I want to be able to see comments for any existing Connections games.
* On the `/connections/:connections_id` details page for a Connections game, I can click a button to show all comments associated with this game.
    * On each comment, I can see the username of whoever posted the comment as well as the comment body.
* On the /users/:user_id/comments index page, I want to be able to see all comments by a specific user.

## Creating comments
* As a signed-in user, I want to be able to post comments for any existing Connections games.
* On the `/connections/:connections_id` details page for a Connections game, I can click a button to access a create comment modal.
    * Submitting the create comment modal will post a comment to the Connections game.

## Updating comments
* As a signed-in user, I want to be able to update comments for any existing Connections games.
* Any place my comment is displayed will have a button that opens an update comment modal.
    * The update comment modal will have fields pre-populated
    * Clicking submit on the modal will change the existing comment

## Deleting comments
* As a signed-in user, I want to be able to delete comments for any existing Connections games.
* Any place my comment is displayed will have a button that opens a delete confirmation modal.
    * Clicking submit on the modal will permanently delete the existing comment