# Bickr Routes
## Frontend Routes

* `/login`
* `/signup`
* `/dashboard` - photo dashboard, homepage
* `/users/:userId` - user profile
* `/photos/new` - upload/create a photo
* `/photos/:photoId` - show a photo
* `/photos/:photoId/edit` - update a photo
* `/albums/:albumId` - show an album

## API Endpoints
### users
`GET /api/users` - returns the user information for the User Search feature

 `POST /api/session`

 `DELETE /api/session`

`POST /api/users` - sign up

### albums
`GET /api/albums` - dashboard of lots of albums

`GET /api/albums/:id` - single album

`POST /api/albums` - create an album

`PATCH /api/albums/:id` - update an Album

`DELETE /api/albums/:id` - delete an Album

### photos
`GET /api/photos` - returns relevant photos (filtered by data/params)

`GET /api/photos/:id` - returns photos

`POST /api/photos` - uploads/creates a photo

`PATCH /api/photos/:id` - edit a photo

`DELETE /api/photos/:id` - remove a photo

### comments
`POST /api/photos/:photo_id/comments`

`DELETE /api/comments/:id`