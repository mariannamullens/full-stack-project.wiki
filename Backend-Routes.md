# Backend Routes

## HTML

* `GET` `StaticPagesController#root`

## API Endpoints

### `session`
* `POST` `/api/session` - log in
* `DELETE` `/api/session` - log out

### `users`
* `POST` `/api/users` - sign Up
* `GET` `/api/users/:userId` - include bills and friends