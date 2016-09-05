# Download data file
The module is part of enclosing gsc-client library and provides the components to download different layers viewed on the map in gml, kml, gpx, json and wkt files for use on desktop applications.

## Technologies
In order to be compatible with the rest of the gsc-client library, JavaScript is used as the base technology.
OpenLayers is used to export selected box (CTRL + LMB) to diffrent output formats.

## Current Status
This module is not yet developed.


## Dependencies
This library depends on several leading javascript libraries. There is a list below.
* [jQuery](https://jquery.com/)
* [OpenLayers](http://openlayers.org/)


## Testing
**TO DO!** Create unit test and a test page

## Examples
```javascript
// Configure source of the Vector Layer
var vectorSource = new ol.source.Vector({
    url: 'http://openlayers.org/en/v3.18.2/examples/data/geojson/countries.geojson',
    format: new ol.format.GeoJSON()
});
// Configure Vector Layer
var layer = new ol.layer.Vector({
    source: vectorSource
});
// Configure map
var map = new ol.Map({
    layers: [
        new ol.layer.Tile({
            source: new ol.source.OSM()
        }),
        layer
    ],
    renderer: 'canvas',
    target: 'map',
    view: new ol.View({
        center: [0, 0],
        zoom: 2
    })
});
// Add map object and selected layer (to download from)
gsc.download.create(map, layer);
// Generate .kml string
gsc.download.kml();
// Generate .wkt string
gsc.download.wkt();
// Generate .gpx string
gsc.download.gpx();
// Generate .json string
gsc.download.json();
// Pass ol.format.GML and generate .gml string
gsc.download.gml(ol.format.GML);
// Change the layer you want to download data from
gsc.download.addLayer(ol.Layer)
```


**TO DO!** [an example page](http://hub.geosmartcity.eu/gsc-client/examples/index.html)

## Future Work
* Example on geosmartcity.eu page
