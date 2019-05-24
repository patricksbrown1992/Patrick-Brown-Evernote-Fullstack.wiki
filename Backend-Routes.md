# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user's information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `notebooks`
+ `GET /api/notebooks` - returns all notebooks 
+ `GET /api/notebooks/:id` - returns specified notebook
+ `POST /api/notebooks` - creates a notebook
+ `PATCH /api/notebooks/:id` - edit a notebook's title
+ `DELETE /api/notebooks/:id` - destroys a notebook

### `notes`
+ `GET /api/notebooks/:notebook_id/notes` - returns all notes for specified notebook
+ `GET /api/notebooks/:notebook_id/notes/:id` - returns specified note for specified notebook
+ `POST /api/notebooks/:notebook-id/notes` - creates a note for specified notebook
+ `DELETE /api/notebooks/:notebook_id/notes/:id` - deletes a note from a specified notebook
+ `PATCH /api/notebooks/:notebook_id/notes/:id` - updates a specified note from a specified notebook

### `tags`
+ `GET /api/tags` - returns all tags
+ `GET /api/tags/:id` - returns specified tag
+ `POST /api/notebooks/:notebook_id/notes/:note_id/tags` - create new tag
+ `PATCH /api/notebooks/:notebook_id/notes/:note_id/tags/:id` - updates a specified tag in a specified note in a specified notebook
+ `DELETE /api/notebooks/:notebook_id/notes/:note_id/tags:id` - destroys a specified tag in a specified note in a specified notebook
