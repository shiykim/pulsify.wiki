# frontend routes

Our components are organized as follows:
* `Root` 
   *  `App`
       * `NavBar`
       *  (main component)
       *  `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
   * `Front Page` 
* `/login`
   * `SessionForm`
* `/signup` 
   * `SessionForm`
* `/feed`
   * `PlaylistIndex`
       * `PlaylistIndexItem`
* `/users/:userId` 
   * `ProfileComponent`
   * `PlaylistIndex`
       * `PlaylistIndexItem`
* `/playlist/new`
   * `PlaylistForm`
* `/playlist/:playlistId`
   * `PlaylistShow`
* `/playlist/:playlistId/edit`
   * `PlaylistForm`
