# Backend Routes

I still need to figure out how I'm going to handle some of my database calls for bills!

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
* `DELETE` `/api/bills/:billId` - remove bill
* `PATCH` `/api/bills/:billId` - update bill
* `GET` `/api/bills/:billId` - get individual bill information, include comments