# Edit features
The module provides the components to edit, delete and add new features (their attributes and geometry) through WFS-T.

## Technologies
This module depends on jQuery, Bootstrap, OpenLayers (3.16 or higher) and x-editable on client side. Running WFS-T is necessary.

## Current Status
This module is 100% done.

## Dependencies
This library depends on several leading javascript libraries. There is a list below.
* [jQuery](https://jquery.com/)
* [OpenLayers](http://openlayers.org/)
* [Bootstrap](https://getbootstrap.com/)
* [X-editable](https://vitalets.github.io/x-editable/)

## Testing
**TO DO!** Create unit test and a test page

## Examples
`// Selectors for editing popup overlay`
`var container = $('#popup');`
`var content = $('#popup-content');`
`var closer = $('#popup-closer');`

`// Format of the GML`
`var formatGML = new ol.format.GML({`
    `featureNS: 'featureNS',`
    `featureType: 'featureType',`
    `srsName: 'EPSG:4326'`
`});`

`// Standard WFS layer with it's source`
`var layerWFS = new ol.layer.Vector({`
    `source: sourceWFS`
`});`

`// OpenLayers 3 Map object`
`var map = new ol.Map({`
    `target: 'map',`
    `controls: [],`
    `interactions: [`
        `new ol.interaction.MouseWheelZoom(),`
        `new ol.interaction.DragPan()`
    `],`
    `layers: [`
        `layerOSM,`
        `layerWFS`
    `],`
    `view: new ol.View({`
        `projection: 'EPSG:4326',`
        `zoom: 14`
    `})`
`});`

`// Initialisation of the editFeatures, providing Selectors for popup and GUI buttons, ol.Map Object and url to WFS-T`
`gsc.editFeatures.create(container, content, closer, '#mdl-button', map, url);`
`// Adding new layer (and its GML format) in order to edit it.`
`// Adding new layer will result in removing the old one.`
`gsc.editFeatures.addLayer(layerWFS, formatGML);`

**TO DO!** [an example page](http://hub.geosmartcity.eu/gsc-client/examples/index.html)

## Future Work
* Example page on geosmartcity.eu website
