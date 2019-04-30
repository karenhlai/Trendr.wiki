## HTML
* ```GET/ StaticPagesController#root```

## API Endpoints

### ```users```
* ```GET /api/users``` - returns the user information of displayed posts for the User feed feature
* ```GET /api/users/:user_id``` - returns a specific user for displayed post in the User feed
* ```POST /api/users``` - sign up

### ```session```
* ```POST /api/session``` - sign in
* ```DELETE /api/session``` - sign out

### ```posts```
* ```GET /api/posts``` - returns relevant posts (filtered by data/params)
* ```GET /api/posts/:id``` - returns post
* ```POST /api/posts``` - creates a post
* ```PATCH /api/posts/:id``` - edit a post
* ```DELETE /api/posts/:id``` - remove a post

### ```likes```
* ```POST /api/posts/:post_id/likes``` - like a post
* ```DELETE /api/posts/:post_id/likes``` - unlike a post
