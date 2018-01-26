# Flickr Routes
## Frontend Routes

* `/login`
* `/signup`
* `/feed` - photo feed, homepage
* `/users/:userId` - user profile
* `/photos/new` - upload/create a photo
* `/chirps/:chirpId` - show a photo
* `/chirps/:chirpId/edit` - update a photo

## API Endpoints
### users
`GET /api/users` - returns the user information for the User Search feature

`POST /api/users` - sign up
### photos
`GET /api/photos` - returns relevant photos (filtered by data/params)

`GET /api/photos/:id` - returns photos

`POST /api/photos` - uploads/creates a photo

`PATCH /api/photos/:id` - edit a photo

`DELETE /api/photos/:id` - remove a photo
### faves
`POST /api/faves` - fave a photo

`DELETE /api/faves` - unfave a photo