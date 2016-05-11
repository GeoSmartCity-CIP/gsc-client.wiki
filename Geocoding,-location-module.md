This module implements library functions to geocode geographical names into coordinates as well as to reverse geocode coordinates into geographical names. The module relies on a web service to supply coordinates for matching names and for supplying names for specified coordinates.

## Technologies
Developed in JavaScript on the client-side - depending on running instance of GSC Hub

## Current Status
The module is currently under development and testing.

## Dependencies
* [jQuery](https://jquery.com/) for AJAX requests, deferred promises
* [Bootstrap](http://bootstrap.com) for dialogue CSS classes

## Issues

## Overall Readiness
?

## Testing
The testing is being implemented as unit tests using Jasmine.

## Examples
````javascript
// Invoking the geocoding engine, forward geocoding:
// Promise|GeocodingResult gsc.geocode(String name) 
var result = gsc.geocode('Brussels');

// Invoking the geocoding engine, reverse geocoding:
// Promise|GeocodingResult gsc.reverseGeocode(double lon, double lat)
var result = gsc.geocode(4.35, 50.8);

// GeocodingResponse object (valid for both forward and reverse geocoding)
{
    status: 'success',
    count: 1,
    time: 17
    data: [
       {
          geonamesid: 123,
          name: "Brussels",
          variants: "Bruxelles, Bruxelas",
          longitude:4.3500
          latitude: 50.8500 
      }
   ]
}
````
