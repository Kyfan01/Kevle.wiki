# Database Schema and Backend Routes
## Database Schema
![Kevle (1)](https://github.com/Kyfan01/Kevle/assets/143466218/f27bc050-62cb-4995-9712-654f2ff83513)

## Backend Routes

### Users

`GET /api/users`
* Returns the information for all users

`GET /api/users/:id`
* Returns the information for one user

### Sessions
`GET /api/auth/`
* Returns the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

### Connections
`GET /api/connections`
* Returns the information for all Connections games

`GET /api/connections/:connections_id`
* Returns the detailed information for one Connections game

`POST /api/connections`
* Creates a new connections game

`PUT /api/connections/:connections_id`
* Updates the information for one Connections game

`DELETE /api/connections/:connections_id`
* Deletes a Connections game

### Comments
`GET /api/comments`
* Returns the information for all comments

`GET /api/comments/:comment_id`
* Returns the detailed information for one comment

`POST /api/comments`
* Creates a new comment

`PUT /api/comments/:comment_id`
* Updates the information for one comment

`DELETE /api/comments/:comment_id`
* Deletes a comment