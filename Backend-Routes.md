# users
* GET /api/users - returns the user information of displayed chirps and for the User Search feature
* POST /api/users - sign up

# session
* POST /api/session - log in
* DELETE /api/session - log out



# restaurants
* GET /api/restaurants - returns relevant resturants (filtered by location)
* GET /api/restaurants/:id - returns restaurant



# reviews
* POST /api/chirps/:chirp_id/review - like a chirp
* DELETE /api/chirps/:chirp_id/likes - unlike a chirp