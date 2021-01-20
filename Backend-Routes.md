# Backend Routes
## HTML 
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/show` - returns users owned albums, follows
* `POST /api/users` - for sign up

### `session`
* `POST /api/session/` - user login
* `DELETE /api/session/` - user logout

### `artists`
* `GET /api/artist/show` - returns artist bio, artist id, albums

### `albums`
* `GET /api/albums/show` - returns album info, song info, users who own album

### `follows`
* `GET /api/user/follows` - returns bands followed by specific user
* `GET /api/artist/follows/:id` - returns all followers of specific artist
* `PATCH /api/follows/:id` - adds user to artist's follow list,`
* `DELETE /api/follows/:id`- removes user from band's follow list

### `songs`
* `GET /api/albums/songs` - returns song info, album info, artist info


### Purchases
* `GET /api/users/purchases` - returns users collection of purchased albums
* `GET /api/purchases/:id` - add album to users collection 


