## HTML 
* `GET` / - `StaticPagesController#FrontendIndex`

## API Endpoints 
`users`
* `GET /api/users` - returns the user information
* `POST /api/users` - sign up

`session`
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`events`
* `GET /api/events` - returns relevant events (filtered by data/params)
* `GET /api/events/:id` - returns event
* `POST /api/events` - creates an event
* `PATCH /api/events/:id` - edit an event
* `DELETE /api/events/:id` - remove an event

`categories`
* `GET /api/categories` - returns all categories
* `GET /api/categories/:id` - returns events for a specific category

`tickets`
* `GET /api/tickets` - returns the user's tickets
* `POST /api/tickets` - purchase a ticket
* `DELETE /api/tickets/:id` - cancel a ticket

`likes`
* `POST /api/likes` - like an event
* `DELETE /api/likes/:id` - unlike an event