## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many saved_recipes`
+ `has_many ratings`
+ `has_many notes`
+ `has_many recipes through saved_recipes`

## `recipes`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed, unique |
| `cooking_time`    | string    | not null                  |
| `description`     | text      | not null                  |
| `ingredients`     | text      | not null                  |
| `preparation`     | text      | not null                  |
| `difficulty`      | string    | not null                  |
| `category`        | string    | not null                  |

+ `has_many notes`
+ `has_many saved_recipes`
+ `has_many users through saved_recipes`
+ `has_many ratings`
  
## `notes`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `recipe_id`          | integer   | not null, indexed, foreign key |
| `body`               | text      | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `reviewer_name`      | string    | not null                       |

+ `recipe_id` references `recipes`
+ `author_id` references `users`
+ index on `author_id`
+ `belongs_to author`
+ `belongs_to recipe`

## `ratings`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, indexed, foreign key |
| `recipe_id`          | integer   | not null, indexed, foreign key |
| `rating`             | integer   | not null                       |

+ `user_id` references `users`
+ `recipe_id` references `recipes`
+ `belongs_to user`
+ `belongs_to recipe`


## `saved_recipes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `recipe_id`       | integer   | not null, indexed, foreign key |

+ `user_id` references `users`
+ `recipe_id` references `recipes`
+ `belongs_to user`
+ `belongs_to recipe`
  