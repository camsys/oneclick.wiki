# General API Notes

## Format of URL

    <base_url>/api/v1/<object>/<method>

## Authentication

In order to make trip requests, save personal POIs and other actions that require a user to be logged in a X-User-Email and X-User-Token must be passed along with the request as a header. 

Example: 

    --header "X-User-Email: dedwards@camsys.com" --header "X-User-Token: vEUuxxx5zH9Z1wgZQ7PU"

If these headers are not provided, then it is assumed that a guest users is making the request.


## Places & POIs

The Google Place format is used to represent all places.

Relevant section of the API document is here: [https://developers.google.com/places/webservice/details#PlaceDetailsResults](https://developers.google.com/places/webservice/details#PlaceDetailsResults)


# API Calls

## 1. Sign In

### Description

Establishes user identity for further interaction with the system.  

### URL
    
    POST /api/v1/sign_in 

### Request

**Include the following Parameters**	

* email 
* password

**Example**

    {
      "session": 
        {
          "email": "dedwards@camsys.com",
          "password": "welcome1"
        }
    }

### Results

**Success**

Email address and an authentication token.  The Authentication token must be passed in all future API requests.

    {"email":"dedwards@camsys.com","authentication_token":"vEUuxxx5zH9Z1wgZQ7PU"}

**Failure**

An error message.

## 2. Sign Out

### Description 

Logout a user.  (Invalidate the authentication token.)

### URL

    POST api/v1/sign_out

### Request

**Include the following Parameters**	

* user_token

**Example**

    {"user_token":"dt8bjR77UV3sP1u7S6U-"}

### Results

**Success**

True

**Failure**

False