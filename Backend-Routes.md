# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## TBR Board

* A logged in user can view, create, update, and delete their TBR boards.

  * `GET /api/boards/session`
  * `POST /api/boards`
  * `PUT /api/boards/:boardId`
  * `DELETE /api/boards/:boardId`


## Books in a TBR board

* A logged in user can view, add, update, and delete any of the books they've added to their TBR board.

  * `GET api/boards/:boardId/books`
  * `POST api/boards/:boardId/books`
  * `PUT api/boards/:boardId/books`
  * `DELETE api/boards/:boardId/books/:bookId`


## Authors and Books

* A user can view a list of authors and their associated books

  * `GET api/authors`
  * `GET api/authors/:authorId`

## Reviews

* A user can view, add, update, and delete reviews on a particular book

  * `GET api/books/:bookId/reviews`
  * `POST api/books/:bookId/reviews`
  * `PUT api/books/:bookId/reviews/:reviewId`
  * `DELETE api/books/:bookId/reviews/:reviewId`

## Recommendations

* A user can view, add, and delete recommendations for a perticular book

  * `GET api/books/:bookId/recommendations`
  * `POST api/books/:bookId/recommendations`
  * `DELETE api/books/:bookId/recommendation/:recId`
