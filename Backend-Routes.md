## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### session
* `POST /api/session - sign in` 
* `DELETE /api/session - sign out`

### User
* `GET /api/users/:id - returns the specific user information of displayed posted reviews` 

### Book
* `GET /api/books - returns all books`
* `GET /api/books/:id - returns book`

### Review
* `GET /api/books/:bookId/reviews - returns all reviews for the specific book`
* `POST /api/books/:bookId/reviews - creates a review`
* `PATCH /api/books/:bookId/reviews/:id - edits a review`
* `DELETE /api/books/:bookId/reviews/:id - deletes a review`

### Wishlist
* `GET /api/users/:userId/wishlists - return all wishlist`
* `POST /api/users/:userId/wishlists - adds a wishlist`
* `PATCH /api/users/:userId/wishlists/:id - edits a wishlist`
* `DELETE /api/users/:userId/wishlists/:id - deletes a wishlist`

### Cart
* `GET /api/cart/:userId - return cart items`
* `POST /api/cart/:userId - Add a book to cart`
* `DELETE /api/cart/:userId - Delete a book from cart`
