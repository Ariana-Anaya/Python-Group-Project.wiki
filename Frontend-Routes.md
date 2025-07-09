User-facing routes

/login

Log in page
This page displays a login form for users to access their accounts.

GET /login
POST /login

/signup

Sign up page
This page displays a signup form for users to create an account.

GET /signup
POST /signup

/

Home page
This page displays the ten most recent posts (or items) along with their associated likes or reactions. The navigation bar updates based on login state. Logged-in users can like/unlike posts and edit/delete their own content.

GET /
POST /posts/:id/likes
DELETE /posts/:id/likes

/posts

New post form
This page displays a form that allows a logged-in user to create a new post or item. The navigation bar appears at the top of the page.

POST /posts

/posts/:id

Post detail page
This page displays a single post or item in full detail, including associated comments and likes. Logged-in users can like/unlike the post and comments, add comments, and edit/delete their own comments or posts.

GET /posts/:id
POST /posts/:id/likes
DELETE /posts/:id/likes
POST /posts/:id/comments
DELETE /posts/:id/comments

/posts/:id/edit

Edit post form
This page allows the owner of a post to update it. It is only accessible to the user who created the post.

GET /posts/:id/edit
POST /posts/:id/edit

/profile

User profile page
Displays information about the currently logged-in user. Includes links to edit profile settings or view user-specific data.

GET /profile

/logout

Logout action
Clears the current session and redirects the user to the homepage.

GET /logout

