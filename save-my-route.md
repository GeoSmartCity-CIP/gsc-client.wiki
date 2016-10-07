# Saving user generated routes

This module enables a user to save a route returned by the routing service to the users profile. It relies on a running instance of the GSC data catalogue for persistent data storage. The route is serialized to a GeoJSON string and is stored linked to a registerred user account on a remote server.

## API
The API is available at GitHub in the file [src/routing/routing.js](https://github.com/GeoSmartCity-CIP/gsc-client/blob/develop/src/routing/routing.js).

## Dependencies
The save route functionality relies on [jQuery](https://jquery.com/), [Bootstrap](http://bootstrap.com) and a running instance of the GSC Datacatalogue for persistent storage.

## Examples
### Save a route
````
gsc.user.login() // All requests must take place inside a valid user session
     .then(function(success)) {
         var r = new gsc.routing.Route();
         gsc.routing.addRoute(r)
             .then(function(routeResponse) {
                 var addedRoute = routeResponse.data;
                 // Do something with the saved route
             }, function(err) {
                 // Could not save the route
                 console.debug('Could not save route: ' + err);
             });
     }, function(err) {
         // Could not login user
         console.debug('Could not authenticate user: ' + err);
     );
````

### Retrieve a list of routes
````
gsc.routing,getRouteList() // Load the existing routes
     .then(function(routeList) {
     
         // Pick a route to remove, must check if list has elements...
         var routeToRemove = routeList[0];
         
         gsc.routing.removeRoute(routeToRemove)
             .then(function(removeRouteResponse) {
                 var removedRoute = removeRouteResponse.data;
                 // Do something with the removed route
             }, function(err) {
                 // Handle error
                 console.debug('An error occurred while removing route: ' + err);
             });
     }, function(err) {
         // Handle error
         console.debug('User authentication failed: ' + err);
     });
````

### Remove a saved route
````
gsc.routing,getRouteList() // Load the existing routes
     .then(function(routeList) {
     
         // Pick a route to remove, must check if list has elements...
         var routeToRemove = routeList[0];
         
         gsc.routing.removeRoute(routeToRemove)
             .then(function(removeRouteResponse) {
                 var removedRoute = removeRouteResponse.data;
                 // Do something with the removed route
             }, function(err) {
                 // Handle error
                 console.debug('An error occurred while removing route: ' + err);
             });
     }, function(err) {
         // Handle error
         console.debug('User authentication failed: ' + err);
     });
````
<!--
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
-->