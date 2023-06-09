## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many saved_recipes`
+ `has_many notes`
+ `has_many ratings`

## `recipes`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed, unique |
| `cooking_time`    | string    | not null                  |
| `difficulty`      | string    | not null                  |
| `user_rating_avg` | float     | not null                  |

+ `has_many notes`
+ `has_many ratings`
  
## `notes`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `recipe_id`          | integer   | not null, indexed, foreign key |
| `body`               | text      | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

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
  