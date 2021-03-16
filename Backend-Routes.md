## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### Users
* `POST /api/users - sign up`

### Session
* `POST /api/session - sign in` 
* `DELETE /api/session - sign out`

### Books
* `GET /api/books - 1.returns all books  2, returns selected books based on the query search by title/category, otherwise, returns all books`
* `GET /api/books/:id - returns the specific book and its reviews`

### Reviews
* `POST /api/books/:bookId/reviews - creates a review`
* `PATCH /api/reviews/:id/edit - edits a review`
* `DELETE /api/reviews/:id - deletes a review`

### Cart
* `GET /api/cart - return cart items to the current user's cart`
* `POST /api/cart/:bookId  - add a book to the current user's cart`
* `DELETE /api/cart/:bookId  - delete a book from the current user's cart`

## Bonus:

### Wishlists
* `GET /api/wishlists - return all wishlist`
* `POST /api/wishlists - adds a wishlist`
* `PATCH /api/wishlists/:id - edits a wishlist`
* `DELETE /api/wishlists/:id - deletes a wishlist`

### User Profile
* `GET /api/users/:id - returns the specific user information and displayed posted reviews`

