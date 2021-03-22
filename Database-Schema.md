## Users

|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## Reviews

| Column Name | Data Type |             Details            |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| body        | text      | not null                       |
| rating      | integer   | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| book_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `user_id` references `users`
* `book_id` references `books`

## CartItems:

| column name | data type |           constraints          |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| book_id     | integer   | not null, foreign key          |
| quantity    | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `user_id` references `users`
* `book_id` references `books`
* `cart_id` references `cartItems`
* `index on [:user_id, :book_id]`, `unique: true`
 
## Books

| Column Name      | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| title            | string    | not null                       |
| description      | string    |                                |
| category         | string    | indexed                        |
| publication_date | date      |                                |
| image_url        | string    |                                |
| author_id        | integer   | not null, indexed, foreign key |

* `author_id` references `authors`
* `category` inclusion: `{ in: arts, biographies, business, children, cookbooks, history, literature, mystery, romance, fantasy, teens}`

## Authors

| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null              |
| biography     | string    |                       |

## Prices

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| book_id     | integer   | not null, indexed     |
| book_format | string    | not null, indexed     |
| price       | float     | not null              |

* `book_id` references `books`
* `price` is stored in `dollars`
* `index on [:book_id, :book_format]`, `unique: true`
* `book_format` inclusion: `{ in: paperback, kindle, audiobook, hardcopy, audio CD }`


# Bonus:

## WishLists

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| book_id     | integer   | not null, indexed, unique |
| user_id     | integer   | not null, indexed, unique |

* `user_id` references `users`
* `book_id` references `books`
