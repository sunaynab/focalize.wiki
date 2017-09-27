# Routes
## API Endpoints

## `users`
* `GET /api/users` - returns the user information for the user profile page
* `POST /api/users` - create new user account

## `photos`
* `GET /api/photos` - returns relevant photos of users that current user is following (by default users will follow the user "focalize" when they sign up.)
* `GET /api/photos/:id` - returns photo
* `POST /api/photos` - upload a photo
* `DELETE /api/photos/:id` - remove a photo

## `follows`
* `POST /api/follows` - follow a user
* `DELETE /api/follows/:id` - unfollow a user

(OR)

* `POST /api/users/:userId/follow`
* `DELETE /api/users/:userId/follow/:id`

`follows` does not have a `GET` route because these routes will render the `api/users/show.json.jbuilder` view. 

## Frontend Routes
* `/sign-in`
* `/sign-up`
* `/feed` - Home Feed
* `/following` - Following page
* `/users/:userId` - User Profile
* `/photos/new` - Upload a Photo
* `/photos/:photoId` - Photo Details
