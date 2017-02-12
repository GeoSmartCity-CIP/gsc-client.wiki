A simple interface to the most commonly used capabilities of the GSC platform is implemented as a lightweight JavaScript library, suitable for rapid application development using HTML5 and JavaScript as development technologies.

gsc.js is a productivity library for rapid spatial web application development. The library builds on jQuery, OpenLayers3 and invokes methods from an instance of the GeoSmartCity Hub.

Implementation of the library is split into modules to support reusability of code among client applications as much as possible. The following modules were identified:

<table>
    <tbody>
        <tr>
            <th>#</th>
            <th>Module</th>
            <th>Type</th>
            <th>Responsibility</th>
            <th>Status</th>

        </tr>

        <tr>
            <td>1</rd>
            <td><a href="view-browse-map">View/Browse Map</a></td>
            <td>common</td>
            <td>SINERGIS</td>
            <td>100%</td>
        </tr>

        <tr>
            <td>2</td>
            <td><a href="filter-on-attributes">Filter on Attributes</a></td>
            <td>common</td>
            <td>SINERGIS</td>
            <td>100%</td>  
        </tr>

        <tr>
            <td>3</td>
            <td><a href="info-on-feature">Info on Feature</a></td>
            <td>common</td>
            <td>SINERGIS</td>
            <td>100%</td>
        </tr>

        <!--<tr>
            <td>4</td>
            <td><a href="dashboard-stat">Dashboard / stats at (sub)municipal level</a></td>
            <td>common</td>
            <td>SINERGIS</td>
            <td>Used by a pilot?</td>
        </tr>-->

        <tr>
            <td>5</td>
            <td><a href="registration">Self-registration</a></td>
            <td>common</td>
            <td>AVINET</td>
            <td>100%</td>
        </tr>

        <tr>
            <td>6</td>
            <td><a href="Authentication-module">Authentication</a></td>
            <td>common</td>
            <td>AVINET</td>
            <td>100%</td>
        </tr>

        <tr>
            <td>7</td>
            <td><a href="Geocoding, location module">Geocoding/Locate</a></td>
            <td>common</td>
            <td>AVINET</td>
            <td>100%</td>
           
        </tr>

        <!--<tr>
            <td>8</td>
            <td><a href="form-data-entry">Form data entry (box, icons, slider)</a></td>
            <td>common</td>
            <td>GEOBID</td>
            <td>???</td>
        </tr>-->

        <tr>
            <td>9</td>
            <td><a href="comment-geo-feature">Comment Geo-feature</a></td>
            <td>common</td>
            <td>TRACASA</td>
            <td>100%</td>
        </tr>
  
        <!--<tr>
            <td>10</td>
            <td><a href="Accessible-map-module">Accessible map</a></td>
            <td>specific</td>
            <td>AVINET</td>
            <td>???</td>
        </tr>-->
  
        <tr>
            <td>11</td>
            <td><a href="report">Report</a></td>
            <td>specific</td>
            <td>TRACASA</td>
            <td>100%</td>
        </tr>
  
        <tr>
            <td>12</td>
            <td><a href="edit-features">Edit features</a></td>
            <td>specific</td>
            <td>GEOBID</td>
            <td>100%</td>
        </tr>
  
        <tr>
            <td>13</td>
            <td><a href="routing-planner-results">View routing planner results</a></td>
            <td>specific</td>
            <td>EPSGR</td>
            <td>100%</td>
        </tr>
  
        <tr>
            <td>14</td>
            <td><a href="routing-directions">View Routing Directions</a></td>
            <td>specific</td>
            <td>EPSGR</td>
            <td>100%</td>
        </tr>

        <tr>
            <td>15</td>
            <td><a href="save-my-route">Save My Route</a></td>
            <td>specific</td>
            <td>AVINET</td>
            <td>100%</td>
        </tr>

        <tr>
            <td>16</td>
            <td><a href="Add-Save-my-Location">Add/Save My Location</a></td>
            <td>specific</td>
            <td>AVINET</td>
            <td>100%</td>
        </tr>

        <tr>
            <td>17</td>
            <td><a href="multilingual">Multilingual</a></td>
            <td>specific</td>
            <td>AVINET</td>
            <td>100%</td>
        </tr>

        <tr>
            <td>18</td>
            <td><a href="download-data-file">Download Data File</a></td>
            <td>specific</td>
            <td>GEOBID</td>
            <td>100%</td>
        </tr>

        <tr>
            <td>19</td>
            <td><a href="upload-data-file">Upload Data File</a></td>
            <td>specific</td>
            <td>GEOBID</td>
            <td>100%</td>
        </tr>


        <tr>
            <td>20</td>
            <td><a href="workflow-alert">Workflow Alert/event</a></td>
            <td>specific</td>
            <td>INGRCZ</td>
            <td>100%</td>
        </tr>

        <tr>
            <td>21</td>
            <td><a href="gsc-sos.js">gsc-sos.js and Client Functionality</a></td>
            <td>specific</td>
            <td>TRACASA</td>
            <td>100%</td>
        </tr>
        <!--<tr>
            <td>22</td>
            <td><a href="LayerSwitcherControl">LayerSwitcher control linked to DataCatalogue</a></td>
            <td>Common (New task for consideration)</td>
            <td>Not assigned</td>
            <td>In progress</td>
        </tr>-->
    </tbody>
</table>

The following table shows which pilots use particular modules

| Module                       | Reggio | Turku | Marousi | Girona | Flanders | Oerias | Ruda Śl. | SUM |
|------------------------------|--------|-------|----------|--------|----------|--------|---------|-----|
| View/browse map              | x      | x     | x        | x      | x        | x      | x       | 7   |
| Accessible map               |        |       | x        |        |          |        |         | 1   |
| Filter on attributes         | x      | x     | x        |        |          |        | x       | 4   |
| Info on feature              | x      |       | x        |        |          | x      | x       | 4   |
| Dashboard / stats            | x      |       | x        |        |          | x      | x       | 4   |
| Report                       | x      |       | x        |        |          | x      |         | 3   |
| Self registration            |        | x     | x        |        |          |        | x       | 3   |
| Authentication               |        | x     | x        | x      | x        | x      | x       | 6   |
| Form data entry              |        | x     | x        |        | x        | x      | x       | 5   |
| Edit features                |        |       | x        | x      |          | x      | x       | 4   |
| Geocoding locate             |        | x     | x        | x      | x        | x      |         | 5   |
| View routing planner results |        | x     |          | x      |          |        |         | 2   |
| Save my route                |        | x     |          | x      |          |        |         | 2   |
| Add save my location         |        |       |          |        |          | x      |         | 1   |
| Comment geo feature          |        |       | x        | x      | x        |        | x       | 4   |
| Multilingual                 |        | x     | x        |        |          |        |         | 2   |
| Download data file           |        |       | x        |        |          |        |         | 1   |
| Upload data file             |        |       |          |        |          | x      |         | 1   |
| Workflow alert/event         |        |       |          |        | x        | x      |         | 2   |