# Backend Routes

> ## HTML
* `GET/` `StaticPagesController#root`

> ## API Endpoints

### `Users`
* `POST /api/users` - Create a new user
* `PATCH /api/users/:id` - Edit a user
* `Get /api/users/:id` - Return a users information

### `Session`
* `POST /api/session` - sign in a user
* `DELETE /api/session` - sign out a user

### `Parks`
* `GET /api/parks/:id` - Display park information

### `Trails`
* `GET /api/trails/:id` - Display trail information

### `Reviews`
* `POST /api/reviews` - Create a review
* `PATCH /api/reviews/:id` - Edit a review
* `DELETE /api/review/:id` - Delete a review

### `Photos`
* `POST /api/photos` - Post a photo
* `DELETE /api/photos/:id` - Delete a photo

