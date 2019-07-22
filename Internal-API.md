# Internal server API's

## Articles `/api/articles`

`/` `gets` all articles from DB

`/:category` `gets` all articles in a specific category

`/:id` `deletes` unwanted article from DB

## Posts `/api/posts`

`/` `gets` and `posts` user posts from and to the DB

`/:id` `deletes` user post from DB

## Users `/api/users`

`/` `post` new user

`/:auth0ID` `get` user from DB