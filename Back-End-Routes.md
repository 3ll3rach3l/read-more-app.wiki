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
* DELETE api/books/:id
  * removes book from bookshelf 

## bookshelf
* GET api/bookshelf
  * shows all books on main/"all" book shelf
* GET api/bookshelf/:id
  * shows specific bookshelf
* POST api/bookshelf/:id
  * adds a book to bookshelf
