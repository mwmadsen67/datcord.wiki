# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the user information
+ `POST /api/users` - sign up
+ `PATCH /api/users/:id` - update a user profile

### `session`
+ `GET /api/session` - get session info
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `servers`
+ `GET /api/servers` - returns server list
+ `GET /api/servers/:id` - returns server and associated server info
+ `POST /api/servers` - creates a server
+ `PATCH /api/servers/:id` - updates a server
+ `DELETE /api/servers/:id` - deletes a server

### `server_subscriptions`
+ `POST /api/server_subscriptions` - add someone to a server
+ `DELETE /api/server_subscriptions/:id` - remove someone from a server

### `channels`
+ `GET /api/channels/:id` - fetch one channel and its messages
+ `POST /api/channels` - create a channel
+ `PATCH /api/channels/:id` - update a channel
+ `DELETE /api/channels/:id` - delete a channel

### `messages`
+ `POST /api/messages` - create a message
+ `PATCH /api/messages/:id` - update a message
+ `DELETE /api/messages/:id` - delete a message

