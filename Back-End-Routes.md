# HTML
* GET /
  * Renders home page with a navigation bar which includes all attributes

# API Endpoints
## users
* GET api/users
  * Returns all users
* GET api/users/:userId
  * Returns a user based on userid
* POST api/users
  * Sign-up for an account

## session
* POST api/session
  * Log-in to your account
* DELETE api/session
  * Log-out of your account

## books
* GET api/books
  * shows all books
* GET api/books/:id
  * Returns a book by specific id

## bookshelf
* GET api/bookshelf
  * shows all books on main/"all" book shelf
* PUT api/bookshelf/:id
  * adds a book to specific bookshelf
* DELETE api/bookshelf/bookid
  * removes book from bookshelf 