## Frontend Routes
+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/feed`
  + `PhotoIndex`
    + `PhotoIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `PhotoIndex`
    + `PhotoIndexItem`
+ `/photos/new`
  + `PhotoForm`
+ `/photos/:photoId`
  + `PhotoShow`
  + `PhotoForm (Edit Title/Description)`
  + `CommentComponent`
    + `CommentIndexItem`
  + `TagComponent`
    + `TagIndexItem`