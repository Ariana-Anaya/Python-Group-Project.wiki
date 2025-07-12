
User-facing wireframe routes

/login
Log in page
This page displays a login form for users to access their accounts. It includes fields for username/email and password, and a submit button. Validation errors are shown if login fails.

GET /login
POST /login

/signup
Sign up page
This page displays a signup form for users to create an account. It includes fields for username, email, password, and password confirmation.

GET /signup
POST /signup

/
Home page
This page displays the ten most recent posts (or items), showing each post's title, author, timestamp, and number of likes or reactions. A navigation bar appears at the top and updates based on login state. Logged-in users can like/unlike posts, and edit or delete their own content.

GET /
POST /posts/:id/likes
DELETE /posts/:id/likes

/posts
New post form
This page displays a form for a logged-in user to create a new post or item. The form includes fields for title and body. A navigation bar appears at the top of the page.

POST /posts

/posts/:id
Post detail page
This page displays a single post in full detail, including the title, body, author, timestamp, total likes, and a list of associated comments. Logged-in users can like or unlike the post, add comments, and edit or delete their own comments or posts.

GET /posts/:id
POST /posts/:id/likes
DELETE /posts/:id/likes
POST /posts/:id/comments
DELETE /posts/:id/comments

/posts/:id/edit
Edit post form
This page allows the owner of a post to update it. The form is pre-filled with the existing post content. Only the original author can access this page.

GET /posts/:id/edit
POST /posts/:id/edit

/profile
User profile page
Displays information about the currently logged-in user, including username, bio (if any), and a list of their posts. May also include links to edit profile settings or account preferences.

GET /profile

/logout
Logout action
Clears the current user session and redirects to the homepage. Usually triggered by a logout button in the navigation bar.

GET /logout


![1000002704](https://github.com/user-attachments/assets/70a95cc5-09ca-4b86-8e40-a107b42ebbe9)


![1000002706](https://github.com/user-attachments/assets/f169959a-19d4-42da-8b37-1d04ae4da117)


![1000002705](https://github.com/user-attachments/assets/1d2699b0-d081-4d36-9f00-dde1f0776572)


![20250710_160942](https://github.com/user-attachments/assets/4e8a8f52-d7b7-4b6d-9676-9239a25e87cb)



