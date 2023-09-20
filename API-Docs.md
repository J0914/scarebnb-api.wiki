# Note

All non-get requests require a valid XSRF token and _csrf token in the headers. You cannot make non-get requests to this API outside of the application. 

# Haunts

## View all Haunts

Fetches all existing haunts.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /haunts
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: Returns array of all haunt objects

* Error response: Couldn't find Haunts
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Haunts couldn't be found",
      "statusCode": 404
    }
    ```

## View a Haunt

Fetches an existing haunt.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /haunts/:hauntId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: returns single requested haunt object

* Error response: Couldn't find Haunt with specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Haunt ${hauntId} couldn't be found",
      "statusCode": 404
    }
    ```

## Create a Haunt

Creates a new haunt.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /haunts
  * Body: 

    ```json
    {
      "hostId": 43,
      "title": "a haunt",
      "description": "This place is so spooky. We have a minimum of 10 ghosts that regularly haunt the property.",
      "street": "123 scary ln",
      "city": "Palmer",
      "State": "Alaska",
      "zip_code": 99645,
      "max_guests": 4,
      "beds": 3,
      "bedrooms": 2,
      "bathrooms": 2,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body: returns created haunt object including images and amenities eager loaded.

* Error response: Couldn't create a Haunt
  * Status Code: 409
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Haunt couldn't be created, please check your inputs",
      "statusCode": 409
    }
    ```

## Edit a Haunt

Edits an existing haunt.

* Require Authentication: true
* Require proper authorization: Haunt must belong to the current user
* Request
  * Method: PUT
  * URL: /haunts/:hauntId
  * Body: 

    ```json
    // can include one or more of the following key-value pairs to be updated. Does not need all.
    {
      "id": 78945
      "hostId": 43,
      "title": "a haunt",
      "description": "This place is so spooky. We have a minimum of 10 ghosts that regularly haunt the property.",
      "street": "123 scary ln",
      "city": "Palmer",
      "State": "Alaska",
      "zip_code": 99645,
      "max_guests": 4,
      "beds": 3,
      "bedrooms": 2,
      "bathrooms": 2,
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers: 
    * Content-Type: application/json
  * Body: Returns updated haunt object including images and amenities eager loaded.

* Error response: Couldn't edit this Haunt 
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Haunt ${hauntId} couldn't be found",
      "statusCode": 404
    }
    ```

## Delete a Haunt

Deletes an existing haunt.

* Require Authentication: true
* Require proper authorization: Haunt must belong to the current user
* Request
  * Method: DELETE
  * URL: /haunts/:hauntId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200 
    }
    ```

* Error response: Couldn't find a Haunt with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Haunt ${hauntId} couldn't be found",
      "statusCode": 404
    }
    ```

# Bookings

## View all bookings

Fetches a list of the current user's bookings.

* Require Authentication: true
* Require proper authorization: Bookings must belong to the current user
* Request
  * Method: GET
  * URL: /bookings
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: Returns array of all bookings objects for userId

* Error response: Couldn't find bookings for this user
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bookings for user ${user.id} couldn't be found",
      "statusCode": 404
    }
    ```

## View a booking

Fetches a booking for the current user.

* Require Authentication: true
* Require proper authorization: Booking must belong to the current user
* Request
  * Method: GET
  * URL: /bookings/:bookingId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: Returns single requested booking object

* Error response: Couldn't find this booking
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Booking ${bookingId} couldn't be found",
      "statusCode": 404
    }
    ```

## Create a Booking

Creates a new Booking.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /bookings
  * Body: 

    ```json
    {
      "hauntId": 345,
      "userId": 32,
      "first_name": "Jane",
      "email": "janedoe@gmail.com",
      "check_in": "09/18/2023",
      "check_out": "09/25/2023",
      "num_guests": 3,
      "message": "I'm so excited to stay, please update me on any information I need before arriving."
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body: Returns created booking object

* Error response: Couldn't create Booking
  * Status Code: 409
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Booking couldn't be created, please check your inputs",
      "statusCode": 409
    }
    ```

## Delete a Booking

Deletes an existing Booking.

* Require Authentication: true
* Require proper authorization: Booking must belong to the current user
* Request
  * Method: DELETE
  * URL: /bookings/:bookingId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successful",
      "statusCode": 200 
    }
    ```

* Error response: Couldn't delete Booking
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Booking ${bookingId} couldn't be found",
      "statusCode": 404
    }
    ```

# Reviews

## View all Reviews for Haunt

Fetches a list of the selected Haunt's Reviews.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /reviews/:hauntId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: returns array of all review objects with a matching hauntId

* Error response: Couldn't find reviews with this hauntId
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Reviews for Haunt ${hauntId} couldn't be found",
      "statusCode": 404
    }
    ```

## Create a Review

Creates a new Review.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /reviews/:hauntId
  * Body: 

    ```json
    {
      "hauntId": 345,
      "userId": 32,
      "body": "I was so scared the whole time. the ghosts stole my socks."
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body: Returns created review object

* Error response: Couldn't create Review
  * Status Code: 409
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be created, please check your inputs",
      "statusCode": 409
    }
    ```

## Edit a Review

edits an existing Review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: PUT
  * URL: /reviews/:reviewId
  * Body: 

    ```json
    {
      "id": 4568,
      "hauntId": 345,
      "userId": 32,
      "first_name": "Jane",
      "body": "I was so scared the whole time. the ghosts stole my socks."
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body: Returns edited review object

* Error response: Couldn't edit Review
  * Status Code: 409
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review ${reviewId} couldn't be found",
      "statusCode": 404
    }
    ```

## Delete a Review

Deletes an existing Review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: DELETE
  * URL: /review/:reviewId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successful",
      "statusCode": 200 
    }
    ```

* Error response: Couldn't delete review
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review ${reviewId} couldn't be found",
      "statusCode": 404
    }
    ```

# Favorites

## View all favorites

Fetches all existing favorites for current user.

* Require Authentication: true
* Require proper authorization: favorite must belong to the current user
* Request
  * Method: GET
  * URL: /favorites/:userId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: Returns array of all haunt objects that have been favorited

* Error response: Couldn't find Favorite Haunts
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Favorite Haunts couldn't be found",
      "statusCode": 404
    }
    ```

## Create a Favorite

Creates a new Favorite.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /favorites
  * Body: 

    ```json
    {
      "userId": 32,
      "hauntId": 3423,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    {
      "message": "Successful",
      "statusCode": 200 
    }
    ```

* Error response: Couldn't create Favorite
  * Status Code: 409
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Favorite couldn't be created, please check your inputs",
      "statusCode": 409
    }
    ```

## Delete a Favorite

Deletes an existing Favorite.

* Require Authentication: true
* Require proper authorization: Favorite must belong to the current user
* Request
  * Method: DELETE
  * URL: /favorites/:favoriteId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successful",
      "statusCode": 200 
    }
    ```

* Error response: Couldn't delete favorite
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Favorite ${favoriteId} couldn't be found",
      "statusCode": 404
    }
    ```