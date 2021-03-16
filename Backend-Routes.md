## HTML
* `GET / RootController#root`

## API Endpoints

### Users
* `GET /api/users/:id - returns the specific user information and displayed posted reviews`
* `POST /api/users - sign up`

### Session
* `POST /api/session - sign in` 
* `DELETE /api/session - sign out`

### Books
* `GET /api/books - returns all books`
* `GET /api/books/:id - returns the specific book and its reviews`

### Reviews
* `POST /api/books/:bookId/reviews - creates a review`
* `PATCH /api/reviews/:id/edit - edits a review`
* `DELETE /api/reviews/:id - deletes a review`

### Carts
* `GET /api/carts - return current items in the cart for the current user`
* `POST /api/carts/:bookId  - Add a book to the current user's cart`
* `DELETE /api/carts/:bookId  - Delete a book from the current user's cart`

## Bonus:

### Wishlists
* `GET /api/wishlists - return all wishlist`
* `POST /api/wishlists - adds a wishlist`
* `PATCH /api/wishlists/:id - edits a wishlist`
* `DELETE /api/wishlists/:id - deletes a wishlist`

