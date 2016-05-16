# Saving user generated routes

This module enables a user to save a route returned by the routing service to the users profile. It relies on a running instance of the GSC data catalogue for persistent data storage. The route is serialized to a GeoJSON string and is stored linked to a registerred user account on a remote server.

## Technologies
Developed in JavaScript relying on a running instance of GSC data catalogue web services.

## Current Status
The module is currently under development and testing.

## Dependencies
* [jQuery](https://jquery.com/) for AJAX requests
* [Bootstrap](http://bootstrap.com) for dialogue CSS classes

## Issues

## Overall Readiness
?

## Deadline
Mid of June

## Testing
The testing is implemented as unit tests using Qunit to verify the technical performance, operation of the service.

## Examples
````
// Specification of the Route object
{
   id: 1|null // Unique system generated id of route 
   name: 'A to B', // User specified name for the saved route
   distance: 4500,
   segments:
      [
         {
             seq: 1, // Order in route
             geometry: {...}, // GeoJSON geometry
             streetName: "Street name", // Name of street
             distance: 1250 // Distance in meters
         },
         {...}
     ],
}

// Save a route
// void gsc.saveRoute(RouteObject[])

// Get all routes
// RouteListResponse gsc.getRoutes()

var routes = gsc.getRoutes(); // Returns a response object where the data object is an array of route ids/names

// Specification of the array mentioned above
[
   {id: 1, name: 'Name of route'},
   {id: 2, name: 'Name of route'},
   {id: 3, name: 'Name of route'},
   {id: 4, name: 'Name of route'}
]

// Get single route
// RouteResponse gsc.getRoute(number routeId)

var route = gsc.getRoute(1); // Returns a response object where the data object is an array of complete route objects

````