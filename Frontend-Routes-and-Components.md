`/`
* `NavBar` - includes log in, sign up, demo login buttons (when NOT logged in) / includes upload and logout buttons (when logged in)
* `Splash`

`/` when logged in
* `PhotoIndex`
  * `PhotoIndexItem`

`/login`
* `NavBar` - includes log in, sign up, demo login buttons
* `SessionForm`

`/signup`
* `NavBar` - includes log in, sign up, demo login buttons
* `SessionForm`

`/users/:userId`
* `NavBar` - includes logo, log in, sign up, upload photo buttons
* `ProfileComponent`
  * `ProfileHeader`
  * `ProfileNavBar` - includes photo stream (PhotoIndex default) and albums buttons
* `PhotoIndex`
  * `PhotoIndexItem`

`/photos/new`
* `UploadPhoto` - just a button AWS

`/photos/:photoId`
* `NavBar` - includes logo, upload photo and logout buttons (when logged in)
* `PhotoShow`
* `CommentsShow`
* `TagsShow`

`/albums/new`
* `NavBar` - includes image, log in, sign up, upload photo buttons (not sure if need)
* `AlbumForm`

`/albums/:albumId` - (goal: page that shows all albums of a specific user)
* `NavBar` - includes image, log in, sign up, upload photo buttons
* `AlbumComponent`
  * `AlbumHeader`
  * `AlbumPhotos`

