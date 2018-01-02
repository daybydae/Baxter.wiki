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
* GET /api/sitters - returns all sitters
* GET /api/sitters/search - returns all relevant sitters filtered by data/params
* GET /api/sitters/:id - returns single sitter

**bookings**
* GET /api/bookings/:id - returns single booking
* POST /api/bookings/new - creates a booking

### Frontend Routes
* /login
* /signup
* /feed - user feed, homepage
* /users/:userId - user profile
* /sitters/:sitterId - sitter profile
* /bookings/:bookingsId - show a specific booking
* /user/bookings - bookings feed for user
