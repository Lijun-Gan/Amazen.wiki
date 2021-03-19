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
* `POST /api/books/:bookId/reviews - creates a book review`
* `DELETE /api/reviews/:id - deletes a book review`

### Cart
* `GET /api/cart - returns cart items to the current user's cart`
* `POST /api/cart/:bookId  - adds a book to the current user's cart`
* `PATCH /api/cart/edit  - edits books quantity in the current user's cart
* `DELETE /api/cart/:bookId  - deletes a book from the current user's cart`

## Bonus:

### Wishlists
* `GET /api/wishlists - returns all wishlist`
* `POST /api/wishlists - adds a wishlist`
* `PATCH /api/wishlists/:id - edits a wishlist`
* `DELETE /api/wishlists/:id - deletes a wishlist`

### User Profile
* `GET /api/users/:id - returns the specific user information and displayed posted reviews`

