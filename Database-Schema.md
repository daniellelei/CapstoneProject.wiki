> Database Schema and Backend Routes![DB_diagram](https://github.com/daniellelei/CapstoneProject/blob/main/assets/DB_diagram.png)

# Backend Routes

## Users

`GET /api/users/`
  * Return the information for all users

`GET /api/users/:id`
  * Return user information for one user

## Sessions

`GET /api/auth/`
  * Return the information for the logged in user

`POST /api/auth/signup`
  * Signs up a new user

`POST /api/auth/login`
  * Logs in a user

`DELETE /api/auth`
  * Logs our a user

## Customizations

`GET /api/customizations/`
  * Return the information for all orders

`GET /api/customizations/:id`
  * Return the information for one order

`POST /api/customizations`
  * Creates a new order

`PUT /api/customizations/:id`
  * Edit an order

`DELETE /api/customizations/:id`
  * Delete an order

## Drinks

`GET /api/drinks/`
  * Return the information for all drinks

`GET /api/drinks/:id`
  * Return the information for one drink

`POST /api/drinks`
  * Creates a new drink

`PUT /api/drinks/:id`
  * Edit a drink

`DELETE /api/drink/:id`
  * Delete a drink

## Reviews

`GET /api/reviews/`
  * Return the information for all reviews

`GET /api/reviews/:id`
  * Return the information for one review

`POST /api/reviews`
  * Creates a new review

`PUT /api/reviews/:id`
  * Edit a review

`DELETE /api/reviews/:id`
  * Delete a review
