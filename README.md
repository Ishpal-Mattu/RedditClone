# Reddit Clone

## 🎯 Objectives

- **Consume** your Reddit API using the client-side JS `fetch` function.
- **Manipulate** the DOM using the JSON data retrieved from your API.

## 🔨 Setup

1. Run the `RedditDB.sql` (Create the database)
2. Make the `.env` file (look at `.env.example`)
3. Download all dependencies (`npm install --omit=dev`)
4. Run the server: `node server.js`

## 👨‍💻 Tech Stack

- `NodeJS`
- `JavasScript`
- `MySQL`
- `Handlebars.js`

**RedditClone uses:**

- **Backend Runtime & Language:** `Node.js` with server-side JavaScript
- **Architecture Pattern:** Layered MVC-style architecture
- **Templating / Views:** `Handlebars`
- **Client-Side Interactivity:** Browser JavaScript using the `fetch()` API for asynchronous HTTP requests
- **Authentication:** Session-based authentication / session management
- **Database & Persistence:** Relational database with core entities (`User`, `Category`, `Post`, `Comment`) and join/associative tables (`post_vote`, `comment_vote`, `bookmarked_post`, `bookmarked_comment`)

## 🔍 What can RedditClone do?

RedditClone is a Node.js discussion web application built around a layered MVC-style architecture (`Model`, `View`, `Controller`, with `Router`, database-backed models, and Handlebars views) with session-based authentication. It supports:

- **Authentication & Session Management:** User login and session tracking to support authenticated actions and personalized views.
- **Content & Categorization:** Core entities for users, categories, posts, and comments backed by a relational schema.
- **Voting (Posts & Comments):** Upvoting and downvoting posts and comments via asynchronous client-side `fetch()` calls to the server API, persisted through `post_vote` and `comment_vote` join tables.
- **Bookmarking (Posts & Comments):** Saving and removing bookmarks on posts and comments for later retrieval, persisted through `bookmarked_post` and `bookmarked_comment` join tables.
- **Activity Profiles:** A profile view aggregating a user's authored posts and comments alongside their votes and bookmarks.
- **Error Handling & Server-Rendered Views:** Exception-based error handling paired with Handlebars templates for rendering pages.

## 🗺️ Routes

| HTTP Method | Path                          | Action                                | Redirect/Template   | Description                                          |
| ----------- | ----------------------------- | ------------------------------------- | ------------------- | ---------------------------------------------------- |
| `GET`       | `/`                           | `HomeController::home`                | `HomeView`          | Display the homepage.                                |
| `ANY`       | `/{garbage}`                  | `ErrorController::error`              | `ErrorView`         | Display a 404 error page.                            |
| `GET`       | `/auth/register`              | `AuthController::getRegisterForm`     | `User/NewFormView`  | Display a form to register a new user.               |
| `GET`       | `/auth/login`                 | `AuthController::getLoginForm`        | `LoginFormView`     | Display a form to log in a user.                     |
| `POST`      | `/auth/login`                 | `AuthController::logIn`               | `/user/{id}`        | Log in a user.                                       |
| `GET`       | `/auth/logout`                | `AuthController::logOut`              | `/`                 | Log out the user.                                    |
| `POST`      | `/user`                       | `UserController::new`                 | `/auth/login`       | Register a user.                                     |
| `GET`       | `/user/{id}`                  | `UserController::show`                | `User/ShowView`     | Display a user's profile where they can edit/delete. |
| `GET`       | `/user/{id}/posts`            | `UserController::getPosts`            | `JSON`              | Display all posts for this user.                     |
| `GET`       | `/user/{id}/comments`         | `UserController::getComments`         | `JSON`              | Display all comments for this user.                  |
| `GET`       | `/user/{id}/postvotes`        | `UserController::getPostVotes`        | `JSON`              | Display all posts this user has voted on.            |
| `GET`       | `/user/{id}/commentvotes`     | `UserController::getCommentVotes`     | `JSON`              | Display all comments this user has voted on.         |
| `GET`       | `/user/{id}/postbookmarks`    | `UserController::getPostBookmarks`    | `JSON`              | Display all post bookmarks for this user.            |
| `GET`       | `/user/{id}/commentbookmarks` | `UserController::getCommentBookmarks` | `JSON`              | Display all comment bookmarks for this user.         |
| `PUT`       | `/user/{id}`                  | `UserController::edit`                | `/user/{id}`        | Edit a user's profile.                               |
| `DELETE`    | `/user/{id}`                  | `UserController::destroy`             | `/user/{id}`        | Deactivate a user's profile.                         |
| `POST`      | `/category`                   | `CategoryController::new`             | `/`                 | Create a new category.                               |
| `GET`       | `/category/{id}`              | `CategoryController::show`            | `Category/ShowView` | Display all posts in a category.                     |
| `GET`       | `/category/{id}/edit`         | `CategoryController::getEditForm`     | `Category/EditView` | Display a form to edit a category.                   |
| `PUT`       | `/category/{id}`              | `CategoryController::edit`            | `/category/{id}`    | Edit category title/description.                     |
| `DELETE`    | `/category/{id}`              | `CategoryController::destroy`         | `/`                 | Deactivate a category.                               |
| `POST`      | `/post`                       | `PostController::new`                 | `/category/{id}`    | Create new post.                                     |
| `GET`       | `/post/{id}`                  | `PostController::show`                | `Post/ShowView`     | Display a post's details and comments.               |
| `GET`       | `/post/{id}/upvote`           | `PostController::upVote`              | `JSON`              | Upvote a post.                                       |
| `GET`       | `/post/{id}/downvote`         | `PostController::downVote`            | `JSON`              | Downvote a post.                                     |
| `GET`       | `/post/{id}/unvote`           | `PostController::unvote`              | `JSON`              | Unvote a post.                                       |
| `GET`       | `/post/{id}/bookmark`         | `PostController::bookmark`            | `JSON`              | Bookmark a post.                                     |
| `GET`       | `/post/{id}/unbookmark`       | `PostController::unbookmark`          | `JSON`              | Unbookmark a post.                                   |
| `GET`       | `/post/{id}/edit`             | `PostController::getEditForm`         | `Post/EditView`     | Display a form to edit a post.                       |
| `PUT`       | `/post/{id}`                  | `PostController::edit`                | `/post/{id}`        | Edit contents of text post.                          |
| `DELETE`    | `/post/{id}`                  | `PostController::destroy`             | `/post/{id}`        | Deactivate a post.                                   |
| `POST`      | `/comment`                    | `CommentController::new`              | `/post/{id}`        | Create a new comment.                                |
| `GET`       | `/comment/{id}`               | `CommentController::show`             | `Comment/ShowView`  | Display a comment along with its replies.            |
| `GET`       | `/comment/{id}/upvote`        | `CommentController::upVote`           | `JSON`              | Upvote a comment.                                    |
| `GET`       | `/comment/{id}/downvote`      | `CommentController::downVote`         | `JSON`              | Downvote a comment.                                  |
| `GET`       | `/comment/{id}/unvote`        | `CommentController::unvote`           | `JSON`              | Unvote a comment.                                    |
| `GET`       | `/comment/{id}/bookmark`      | `CommentController::bookmark`         | `JSON`              | Bookmark a comment.                                  |
| `GET`       | `/comment/{id}/unbookmark`    | `CommentController::unbookmark`       | `JSON`              | Unbookmark a comment.                                |
| `GET`       | `/comment/{id}/edit`          | `CommentController::getEditForm`      | `Comment/EditView`  | Display a form to edit a comment.                    |
| `PUT`       | `/comment/{id}`               | `CommentController::edit`             | `/post/{id}`        | Edit the contents of a comment.                      |
| `DELETE`    | `/comment/{id}`               | `CommentController::destroy`          | `/post/{id}`        | Deactivate a comment.                                |

## 🧪 Tests

1. `tests/models/bookmark.test.js`
2. `tests/controller/bookmark.test.js`
3. `tests/router/bookmark.test.js`
4. `tests/http/bookmark.test.js`
5. `tests/browser/bookmark.test.js`
6. `tests/models/vote.test.js`
7. `tests/controller/vote.test.js`
8. `tests/router/vote.test.js`
9. `tests/http/vote.test.js`
10. `tests/browser/vote.test.js`
11. `browser/post.test.js`: Many posts created successfully.
12. `browser/comment.test.js:`: Many comments created successfully.
