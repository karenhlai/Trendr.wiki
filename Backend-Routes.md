## HTML
* ```GET/``` ```StaticPagesController#root```

## API Endpoints

### ```users```
* ```GET``` ```/api/users``` - returns the user information of displayed posts for the User feed feature
* ```POST /api/users``` - sign up

### ```session```
* ```POST``` ```/api/session``` - sign in
* ```DELETE``` ```/api/session``` - sign out

### ```posts```
* ```GET``` ```/api/chirps``` - returns relevant posts (filtered by data/params)
* ```GET``` ```/api/chirps/:id``` - returns post
* ```POST``` ```/api/chirps``` - creates a post
* ```PATCH``` ```/api/chirps/:id``` - edit a post
* ```DELETE``` ```/api/chirps/:id``` - remove a post

### ```likes```
* ```POST``` ```/api/chirps/:chirp_id/likes``` - like a post
* ```DELETE``` /api/chirps/:chirp_id/likes``` - unlike a post
