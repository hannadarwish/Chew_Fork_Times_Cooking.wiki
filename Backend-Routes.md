# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `recipes`
+ `GET /api/recipes` - returns relevant recipes (filtered by `data`/`params`)
+ `GET /api/recipes/:id` - returns recipe

### `notes`
+ `GET /api/notes`
+ `GET /api/notes/:id`
+ `POST /api/notes` - create a note
+ `PATCH /api/notes/:id` - edit a note
+ `DELETE /api/notes/:id` - remove a note

### `ratings`
+ `POST /api/ratings` - rate a recipe
+ `DELETE /api/ratings/:id` - clear a rating

### `saved_recipes`
+ `GET /api/saved_recipes` - returns all saved recipes
+ `POST /api/saved_recipes` - save a recipe
+ `DELETE /api/saved_recipes/:id` - remove a saved recipe