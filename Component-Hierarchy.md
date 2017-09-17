# Functional Component Hierarchy
* `Root`
  + `App`
    - `NavBar`
    - `Main`

## NavBar
* `NavBar`
  + `SessionButtonsContainer` + `SessionButtons`
    - State: `session`

## Main

### Session
* `SessionFormContainer` + `SessionForm`
  + Route: `/#/signin` and `/#/createnewaccount`
  + State: `errors.signin`

### Photos
* `PhotosContainer` + `PhotoIndex`
  + Route: `/#/feed`
  + State: `photos`, `users`
  + Components:
    - `PhotoIndexItem`
      - State: `photos[:id]`,`users[:id]`, `ui`
* `ProfileIndexContainer` + `PhotosIndex`
  + Route: `/#/users/:userId`
  + State: `photos`, `users`
  + Components: 
    - `PhotoIndexItem`
      - State: `photos[:id]`, `users[:id]`, `ui`
* `FollowingIndexContainer` + `PhotosIndex`
  + Route: `/#/following`
  + State: `users`, `photos`
  + Components:
    - `PhotoIndexItem`
      - State: `photos[:id]`,`users[:id]`, `ui`
* `PhotoShowContainer` + `PhotoShow`
  + Route: `/#/photos/:photoId`
  + State: `photo[:id]`, `users[:id]`, `ui`
* `AddPhotoFormContainer` + `PhotoForm`
  + Route: `/#/photos/new`
  + State: `errors.photoForm`