# Routes
## API Endpoints

## `users`
* `GET /api/users` - returns the user information for the user profile page
* `POST /api/users` - create new user account

## `photos`
* `GET /api/photos` - returns relevant photos
* `GET /api/photos/:id` - returns photo
* `POST /api/photo` - upload a photo
* `DELETE /api/photo/:id` - remove a photo

## `follows`
* `POST /api/follow` - follow a user
* `DELETE /api/follow` - unfollow a user

`follows` does not have a `GET` route because these routes will render the `api/users/show.json.jbuilder` view. 

## Frontend Routes
* `/signin`
* `/createnewaccount`
* `/feed` - Home Feed
* `/following` - Following page
* `/users/:userId` - User Profile
* `/photos/new` - Upload a Photo
* `/photos/:photoId` - Photo Details
