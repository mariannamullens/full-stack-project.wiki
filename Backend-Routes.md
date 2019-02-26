# Backend Routes

## HTML

* `GET` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST` `/api/users`
  * Sign Up

* `GET` `/api/users/:userId`
  * Include bills and friends

### `session`
* `POST` `/api/session` - log in
* `DELETE` `/api/session` - log out