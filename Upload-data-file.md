# Upload data file
The module is part of enclosing gsc-client library and provides the components to upload shp (as zip containing shp shx and dbf), gml, kml and CityGML files and pass them to hub in order to calculate the building solar potential.

Feature need server side API to process upload file which address must be set up in `mod.uploadUrl` variable.
`gsc.upload.fileSize` let you decide of maximum file size (which is checked before uploading)


## Technologies
In order to be compatible with the rest of the gsc-client library, JavaScript is used as the base technology. 

## Current Status
This module is done.

## Dependencies
This library depends on several leading javascript libraries. There is a list below.
* [jQuery](https://jquery.com/)

## Issues

## Overall Readiness
100%

## Testing
Tests provided

## Examples
**DONE** link will be present after merging