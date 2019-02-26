# Backend Routes

## HTML

* `GET` `StaticPagesController#root`

## API Endpoints

### `session`
* `POST` `/api/session` - log in
* `DELETE` `/api/session` - log out

### `users`
* `POST` `/api/users` - sign up
* `GET` `/api/users/:userId` - include bills and friends

### `friends`
* `POST` `/api/friends` - add friend
* `DELETE` `/api/friends/:friendId` - remove friend

### `bills`
* `POST` `/api/bills` - add bill
* `DELETE` `/api/friends/:billId` - remove bill
* `PATCH` `/api/friends/:billId` - update bill