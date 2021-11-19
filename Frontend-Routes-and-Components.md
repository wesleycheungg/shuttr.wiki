`/`
* `NavBar` - includes image, log in, sign up, upload photo buttons
* `PhotosIndex`
  * `PhotoIndexItem`

`/login`
* `NavBar` - includes image, log in, sign up, upload photo buttons
* `SessionLoginForm`

`/signup`
* `NavBar` - includes image, log in, sign up, upload photo buttons
* `SessionSignUpForm`

`/feed` same as `/`?
* `NavBar` - includes image, log in, sign up, upload photo buttons
* `PhotoIndex`
  * `PhotoIndexItem`

`/users/:userId`
* `NavBar` - includes image, log in, sign up, upload photo buttons
* `ProfileComponent`
* `ProfileHeader`
* `ProfileNavBar` - includes photo stream (PhotoIndex default) and albums buttons
* `PhotoIndex`
  * `PhotoIndexItem`

`/photos/new`
* `NavBar` - includes image, log in, sign up, upload photo buttons (not sure if need)
* `AWS`

`/photos/:photoId`
* `NavBar` - includes image, log in, sign up, upload photo buttons
* `PhotoShow`
* `CommentsShow`
* `TagsShow`

`/albums/new`
* `NavBar` - includes image, log in, sign up, upload photo buttons (not sure if need)
* `AlbumForm`

`/albums/:albumId` - (goal: page that shows all albums of a specific user)
* `NavBar` - includes image, log in, sign up, upload photo buttons
* `AlbumShow` ? 

