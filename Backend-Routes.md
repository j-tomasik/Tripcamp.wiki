# Backend Routes
---

## HTML
* `GET / - StaticPagesController#root`

## API Endpoints

## Users
* `GET /api/users` - Sign In
* `POST /api/users` - Sign Up
* `PATCH /api/user/:id` -Edit user info

## Session

* `POST /api/session` - log in
* `DELETE /api/session` - log out

## Spots

* `GET /api/spots` - Show all spots with search capability
* `GET /api/spots/:id` - show page for individual spot
* `POST /api/host/id/spots` - Host can create a spot
* `PATCH /api/host/id/spots/:id` - Host can edit spot
* `DELETE /api/host/spots/spots/:id` - Host can delete spot

## Reviews

* `GET /api/spots/:spot_id/reviews` - show page for individual spots reviews
* `POST /api/UserId/spots/:spot_id/reviews` - like a spot
* `PATCH /api/userId/spots/:spot_id/reviews/:id` - Edit a review
* `DELETE /api/UserId/spots/:spot_id/reviews/:id` - unlike a spot

## Bookings

* `GET /api/bookings` - returns relevant bookings (filtered by data/params)
* `GET /api/bookings/:id` - returns booking
* `POST /api/bookings` - creates a booking
* `PATCH /api/bookings/:id` - edit a booking
* `DELETE /api/bookings/:id` - remove a booking


