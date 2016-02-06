# Crowd-Sourcing Client Library
The crowd-sourcing module is part of enclosing csc-client library and provides communication with [crowd-sourcing server](https://github.com/GeoSmartCity-CIP/crowd-sourcing). The basic functionality provides submition of an event, event listing, retrieving of server configuration, etc.

## Technologies
In order to be compatible with the rest of the gsc-client library, JavaScript is used as the base technology. 

## Current Status
The module is at the moment in an alpha state, i.e. after initial testing.

## Interface
Communication interface of the server is given by [crowd-sourcing.json](https://github.com/GeoSmartCity-CIP/crowd-sourcing/blob/master/server/CrowdSourcing/json-schema/crowd-sourcing.json). It's a JSONSchema document.

## Dependencies
This library depends on several leading javascript libraries. There is a list bellow.
* [jQuery](https://jquery.com/)
* [OpenLayers](http://openlayers.org/)

## Testing
**TO DO!** In addition to unit testing there is an integration test available at [the test page](http://geo.mapshakers.com:222/websites/GSC/test/cs/)

## Examples
**TO DO!** There are some examples available at [an example page](http://hub.geosmartcity.eu/gsc-client/examples/index.html)

## Future Work
* The module is currently used in crowd-sourcing administration web application. The application is under development. It is expected that feedback obtained during the implementation will lead to improvements of the client module.
* Validation will be added. As the communication interface is defined by JSONSchema, validation of outcomming messages can be easily added to the client module.
