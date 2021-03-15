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
* `GET /api/books/:id - returns the specific book`

### Review
* `GET /api/reviews - returns all reviews for the specific book`
* `POST /api/reviews - creates a review`
* `PATCH /api/reviews/:id/edit - edits a review`
* `DELETE /api/reviews/:id - deletes a review`

### Cart
* `GET /api/carts/:id - return current items in the cart`
* `POST /api/carts/:id  - Add a book to the cart`
* `DELETE /api/carts/:id  - Delete a book from cart`

## Bonus:

### Wishlist
* `GET /api/wishlists - return all wishlist`
* `POST /api/wishlists - adds a wishlist`
* `PATCH /api/wishlists/:id - edits a wishlist`
* `DELETE /api/wishlists/:id - deletes a wishlist`

