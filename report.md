###Report
The "Report" module be part of gsc-client. Its basic functionality provides the choice of printing a report with an image map taken from the screen.

##Technologies

In order to be compatible with the rest of the gsc-client library, JavaScript is used as the base technology.

##Current Status

The module is at the moment in developement phase.

-	A first version printing many base layers and  vector layers

-	Many standard paper size and orientation

-	Integration with the gsc.Map object

##Interface

A menu option on the Web viewer will create the report

##Dependencies

This library depends on several leading javascript libraries. There is a list bellow.

jQuery,
OpenLayers 3.15 or upper

Client generated PDF using [jsPDF](https://parall.ax/products/jspdf) or [pdfmake](http://pdfmake.org/).

## Issues
We haven’t feedback still about that external objects (alphanumeric info results of a functionality)  the project collaborators would need add to the report

## Overall Readiness
100%

## Deadline
End of May

##Examples

[Code](https://github.com/GeoSmartCity-CIP/gsc-client/blob/develop/examples/report_example.html)

[View](http://htmlpreview.github.io/?https://github.com/GeoSmartCity-CIP/gsc-client/blob/develop/examples/report_example.html)

##Future Work

- Add external objects to reports like scale bars, title and logo…

- Add alphanumeric information

- Define margins, map position and map size

- Add to github

Testing