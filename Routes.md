# Routes
### HTML

* GET / StaticPagesController#root

### API Endpoints

**users**
* POST /api/users - sign up

**session**
* POST /api/session - log in
* DELETE /api/session - log out

**sitters**
* GET /api/sitters - returns relevant sitters (filtered by data/params)
* GET /api/sitters/:id - returns single sitter

**bookings**
* GET /api/bookings/:id - returns single booking
* POST /api/bookings/new - creates a booking

**reviews**
* POST /api/reviews - posts a review
* DELETE /api/reviews - deletes a review
Note: reviews does not include a GET route because we will have these routes render the api/sitters/show.json.jbuilder view. See Sample State.

### Frontend Routes
* /login
* /signup
* /feed - user feed, homepage
* /users/:userId - user profile
* /sitters/:sitterId - sitter profile
* /reviews/new - create a review
* /reviews/:reviewId - review show
* /bookings/:bookingsId - show a specific booking
* /user/bookings - bookings feed for user
