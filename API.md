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

## 3. Points of Interest Search

### Description

Returns a list of named locations whose names match the supplied search term.  The semantics of the search (i.e. starts with, contains, wildcard, etc) are abstracted from the client.  Default max results limit is something sensible (10?).  If an authentication token is present in the request and includeUserPois = true, then search user’s POIs as well as global POIs, default is global only. 

### URL

    GET /api/v1/places/search

### Request

**Include the following Parameters in the url**	

* search_string _string_
* maxresults _int_
* includeUserPois _boolean_
* pageSize _int_
* resultsPerPage _int_

**Example**

    /api/v1/places/search?search_string=<search_string_including_wildcards>&maxresults=<int>&includeUserPois=<boolean>&pageSize=<int>&resultsPerPage=<int>

### Results

**Success**

* an _array_ of locations, with the name attribute containing the POI name, and scope indicating global or user-defined.
* resultsPerPage _int_
* page _int_
* recordcount _int_ (count of all records matching criteria)

## 4. Get Trip Purposes

### Description

Description: Retrieves a list of trip purposes in presentation order.  The server may silently filter the list based on the user identity.  ‘Selected’ flag is set to true for the purpose that the server has deemed to be most appropriate based on the destination parameter posted.

This service is needed for 1-Click/Ecolane integration in Pennsylvania. 

### URL

    POST /api/v1/trip_purposes/list 

### Request

There are two ways to request this.  

**As a logged-in user, no parameters are needed except for the user's login credentials**	

**As a guest user, pass the following parameter in the header**	

* geometry _google_place_ This location will be used to filter the list of trip purposes

### Results

Returns a json array of trip purposes and optionally one is specified as the default trip purpose.

* name _string_ Display name of the trip purpose
* code _string_ Identifier of the trip purpose
* sort_order _int_ Indicates order that the purposes should be shown.  

**Example**

    {
      "trip_purposes": [
        {
          "name": "Medical Appointment",
          "code": "Medical",
          "sort_order": 1
        },
        {
          "name": "Other",
          "code": "Other",
          "sort_order": 2
        }
      ],
      "default_trip_purpose": "Other"
    }

## 5. Plan (Get Itineraries)

### Description

Retrieves a list of itineraries in presentation order.  

### URL

    POST /api/v1/itineraries/plan

### Request

**Include the following Parameters**	

* trip_purpose _string_
* trip_token:_string_
* optimize _string_ (can be ‘TIME’, ‘TRANSFERS’, or ‘WALKING’, Set to ‘TIME’ time to minimize total trip time.  Set to ‘TRANSFERS’ to minimize transfers, or set to ‘WALKING’ to minimize time spent walking.  If not included, ‘TIME’ is assumed.
* itinerary_requests _array of trip requests_ 
* segment_index _int_ (starting with 0)
* start_location _Google Place_
* end_location: _Google Place_
* trip_time _ISO8601 DateTime_
* departure_type _string_ (valid values are ‘arrive’, ‘depart’)

**Example**

    {
      "trip_purpose": trip_purpose_code,
      "trip_token": unique_trip_token (optional),
      "optimize": optimization_code (optional),
      "itinerary_request": [
        {
          "segment_index": 1,
          "start_location": location element as shown above,
          "end_location": location element as shown above,
          "trip_time”: "2015-03-25T19:30:00.000-04:00",
          "departure_type": "depart"
        },
        {
          "segment_index": 2,
          "start_location": location element as shown above,
          "end_location": location element as shown above,
          "trip_time": "2015-03-25T20:30:00.000-04:00",
          "departure_type": "depart"
        }
      ]
    }

### Results

* trip_id _integer_
* trip_token _string_ Optionally, if specified on the call to create the trip.
* segment_index indicates which segment of the itinerary request the itinerary is related to.
* legs _array_ the indidivual trip legs.  E.g., 1) walk to the bus, 2) take bus #12, 3) walk to destination.
* pre-booking questions {code, options, question} For bookable itineraries, defines additional questions that need to be answered by the traveler.
* trip_token _string_ (Optionally, one can be specified in the call)
