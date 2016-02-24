# Saving user generated routes

This module enables a user to save a route returned by the routing service to the users profile. It relies on a running instance of the gsc_datacatalogue for persistent data storage. The route is serialized to a GeoJSON string and is stored linked to a registerred user account on a remote server.

## Technologies
Developed in JavaScript
Java Servlet CORS web service for storing, retrieving data
PostgreSQL + PostGIS database for persisten storage

## Current Status
Module under development

## Dependencies
* [jQuery](https://jquery.com/) for AJAX requests
* [Bootstrap](http://bootstrap.com) for dialogue CSS classes
* [PostgreSQL](http://postgresql.org) for geocoding data

## Testing
tbd

## Examples
tbd
