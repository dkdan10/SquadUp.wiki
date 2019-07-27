# HTML
* `GET / StaticPagesController#root`

# API Endpoints

## `users`
* `POST /api/users - sign up`
* `GET /api/users/:id - user info for profile page `

## `session`
* `POST /api/session - log in`
* `DELETE /api/session - log out`

## `groups`
* `GET /api/groups - returns relevant groups (filtered by data/params)`
* `GET /api/groups/:id - returns group data for show page`
* `POST /api/group - creates a group`
* `PATCH /api/group/:id - edit a group`
* `DELETE /api/group/:id - delete a group`

## `events`
* `GET /api/events - returns relevant events (filtered by data/params)`
* `GET /api/events/:id - returns event data for show page`
* `POST /api/groups/:groupId/events - creates an event within a group`
* `PATCH /api/events/:id - edit an event`
* `DELETE /api/events/:id - delete an event`

## `messages`
* `GET /api/:chatId/messages - returns messages from a particular chat room`
* `POST /api/:chatId/messages - post message to a particular chat room`
