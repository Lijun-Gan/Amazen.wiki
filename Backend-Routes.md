## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### session
* `POST /api/session - sign in` 
* `DELETE /api/session - sign out`

### User
* `GET /api/users/:id - returns the specific user information of displayed posted reviews` 

### Books
* `GET /api/books - returns all books`
* `GET /api/books/:id - returns book`

### Reviews
* `GET /api/:book_id/reviews - returns all reviews for the specific book`
* `POST /api/:book_id/reviews - creates a review`
* `PATCH /api/:book_id/reviews/:id - edits a review`
* `DELETE /api/:book_id/reviews/:id - deletes a review`

### Wishlist
* `GET /api/wishlists - return all wishlist`
* `POST /api/wishlists - adds a wishlist`
* `PATCH /api/wishlists/:id - edits a wishlist`
* `DELETE /api/wishlists/:id - deletes a wishlist`

### Cart
* `GET /api/cart/:user_id - return cart items`
* `POST /api/cart/:user_id - Add a book to cart`
* `DELETE /api/cart/:user_id - Delete a book from cart`
