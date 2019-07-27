* Root
 * App
   * NavBar
   * (main component goes here)
   * Footer
The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /groups?search
  * GroupIndex
  * GroupIndexItem
* /users/:userId
  * ProfileComponent
  * GroupIndex
  * GroupIndexItem
* /groups/new
  * GroupForm
* /groups/:groupId
  * GroupShow
* /groups/:groupId/edit
  * GroupForm
* /groups/:groupId/events/
  * EventForm
* /events/:eventId
  * EventShow
* /events/edit/:id
  * EventForm
* /chat/:id
  * ChatIndex
  * ChatIndexItem