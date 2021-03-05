# User-Facing Routes

## /login
### Log in page
This page displays a log in form
* `GET /login`
* `POST /login`

## /signup
### Sign up page
This page displays a signup form.
* `GET /signup`
* `POST /signup`

## /stories
### /
This page displays all the stories the user has created
* `GET /stories`

### /create
This page creates a new user story
* `GET /stories/create`
* `POST /stories/create`

### /:id
This page displays a specific story the user has created
* `GET /stories/:id`
* `DELETE /stories/:id`
* `PUT /stories/:id`
