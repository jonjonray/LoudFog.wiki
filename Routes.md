## HTML
 + `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
 + `GET /api/users` - returns all users
 + `GET /api/users/:userId` - returns one user
 + `POST /api/users` - creates new user

### `session`
 + `POST /api/session` - log in
 + `DELETE /api/session` - log out

### `songs`
 + `GET /api/users/:userId/songs` - returns all of a user's uploaded songs
 + `GET /api/songs` - returns all songs (ordered by upload date/time)
 + `GET /api/songs/:songId` - returns one song and all comments under this song via an association (ordered by post date/time)
 + `POST /api/songs` - upload a song
 + `PATCH /api/songs` - edit a song
 + `DELETE /api/songs` - delete a song

## Frontend Routes
 + `/login` -  Displays login modal
 + `/signup` - Displays signup modal
 + `/feed` - Shows all songs once signed in
 + `/users/:userId` - Display user page with all their songs
 + `/songs/:songId` - Display song page with comments
 + `/songs/new` - Displays upload page
 + `/songs/:songId/edit` - Update song

