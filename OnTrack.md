# Welcome to the onTrack wiki!
![Screenshot 2024-11-19 at 12 20 28](https://github.com/user-attachments/assets/14d50334-2b4c-4685-817f-539eb070cadc)

## Users
### Sign Up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* When I'm on the /signup page:
  * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the sign-up form.
    * So that I can seamlessly access the site's functionality.
* When I enter invalid data on the sign-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

### Log in
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* When I'm on the /login page:
  * I would like to be able to enter my email and password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the log-up form.
    * So that I can seamlessly access the site's functionality.
* When I enter invalid data on the log-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
* When I'm on either the /signup or /login pages:
  * I can click on a Demo User button to log me in and allow me access as a normal user.
    * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
As a logged-in user, I want to log out via an easy-to-find logout button on the navigation bar.
* While on any page of the site:
  * I can log out of my account and be redirected to a page displaying recent WorkoutPlanner posts.
    * So that I can easily log out to keep my information secure.

## 1. WorkoutPlanner
### Create WorkoutPlanner Posts
* As a logged-in user, I want to be able to post new WorkoutPlanner posts.
  * When I'm on the /workout-planner/create page:
    * I can write and submit a new WorkoutPlanner post.
      * So that I can share my thoughts and fitness routines with my friends.

### Viewing WorkoutPlanner Posts
As a logged-in or logged-out user, I want to be able to view a selection of the most recent WorkoutPlanner posts.
* When I'm on the /workoutplanner page:
  * I can view the ten most recently posted WorkoutPlanner entries.
    * So that I can read and interact with the thoughts and fitness routines of my friends.
As a logged-in or logged-out user, I want to be able to view a specific WorkoutPlanner post and its associated Comments and Likes.
* When I'm on the /workout-planner/:workout_plannerId
page:
  * I can view the content of the WorkoutPlanner post, as well as the associated Comments and Likes.
    * So that I can read and interact with the thoughts and routines of my friends, and add my own thoughts and comments in the Comments section.

### Updating WorkoutPlanner Posts
As a logged-in user, I want to be able to edit my WorkoutPlanner posts by clicking an Edit button associated with the post anywhere it appears.
* When I'm on the /workout-planner/:workout_plannerId or /user/:userId/workouts pages:
  * I can click "Edit" to make permanent changes to WorkoutPlanner posts I have posted. 
    * So that I can fix any errors I make in my posts.

### Deleting WorkoutPlanner Posts
As a logged-in user, I want to be able to delete my WorkoutPlanner posts by clicking a Delete button associated with the post anywhere it appears.
* When I'm on the /workout-planner/:workout_plannerId or user/:userId/workout-planner pages:
  * I can click "Delete" to permanently delete a post I have posted. 
    * So that when I want to delete something, I can easily remove it.

## 2. Comments
### Create Comments
As a logged-in user, I want to be able to post new comments.
* When I'm on the /workout-planner/:workout_planner:id page:
  * I should be able to click on the "create comment" button.
  * I can write and submit a new comment on a WorkoutPlanner post.
    * So that I can share my comments with my friends about that post.

### Viewing Comments
As a logged-in or logged-out user, I want to be able to view a selection of the most recent comments on a WorkoutPlanner post.
* When I'm on the /workout-planner/:workout_plannerId page:
  * I can view the ten most recently posted comments.
    * So that I can read and interact with the thoughts and fitness routines of my friends.

### Updating Comments
As a logged-in user, I want to be able to edit my comments by clicking an Edit button associated with the WorkoutPlanner post.
* When I'm on the /workout-planner/:workout_plannerId pages:
  * I can click "Edit" to make permanent changes to comments I have posted.
    * So that I can fix my comment or make any changes.

### Deleting Comments
As a logged-in user, I want to be able to delete my comments by clicking a Delete button associated with the WorkoutPlanner post.
* When I'm on the /workout-planner/:workout_plannerId pages:
  * I can click "Delete" to permanently delete a comment I have posted.
    * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## 3. Likes
### Liking a WorkoutPlanner Post
As a logged-in user, I want to be able to like a WorkoutPlanner post.
* When I'm on the /workout-planner/:workout_plannerId
page:
  * I can click on a "Like" button associated with a post.

### Unliking a WorkoutPlanner Post
As a logged-in user, I want to be able to unlike a WorkoutPlanner post.
* When I'm on the /workout-planner/:workout_plannerId
page:
  * If I have already liked a post, I can click the "Like" button again to remove my like.

### Viewing Likes on a WorkoutPlanner Post
As a logged-in or logged-out user, I want to be able to see how many likes a WorkoutPlanner post has.
* When I'm on the /workout-planner/:workout_plannerId
page:
  * I can see the number of likes next to the "Like" button.
    * So that I can view the post's popularity or reception by others.



