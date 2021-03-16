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
|                 |           |                           |

## Reviews

| Column Name | Data Type |             Details            |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| body        | string    | not null                       |
| rating      | integer   | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| book_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## Carts

| Column Name | Data Type |             Details            |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| book_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## Cart_items:

| column name | data type |           constraints          |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not null, primary key          |
| book_id     | integer   | not null, foreign key          |
| cart_id     | integer   | not null, indexed, foreign key |
| quantity    | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


## Books

| Column Name      | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| title            | string    | not null                       |
| description      | string    |                                |
| category         | string    |                                |
| publication_date | date      | not null                       |
| author_id        | integer   | not null, indexed, foreign key |


## Pictures

| Column Name | Data Type |             Details            |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not null, primary key          |
| image_url   | string    | not null                       |
| book_id     | integer   | not null, indexed, foreign key |


## Authors

| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null              |
| Biography     | string    |                       |


## Format 
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| description | string    | not null              |


## Price

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| book_id     | integer   | not null, indexed     |
| format_id   | integer   | not null, indexed     |
| price       | integer   | not null              |

# Bonus:

## WishLists

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| book_id     | integer   | not null, indexed, unique |
| user_id     | integer   | not null, indexed, unique |


