Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (root component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * Splash

* `/login`
  * SessionForm

* `/signup`
  * SessionForm

* `/feed`
  * PostIndex
  * PostIndexItem

* `/users/:userId`
  * ProfileComponent
  * PostIndex
    * PostIndexItem

* `/posts/new`
  * PostForm

* `/posts/:postId`
  * PostShow

* `/posts/:postId/edit`
  * PostForm