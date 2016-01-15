# some findings

* This feature is used in two pilots: OEIRAS ans FLANDERS
* Although there is a native mobile application for crowdsourcing, we need touch-device ready "alert/event platform".
* Geoadmin is too much for this functionality, we need only background map and markers (in clusters). 
* For background map will be used standart rendering of OSM map delivered as TMS.
* There are two main parts:
    * **alert/event info feature** displays event on the map, provides event attributes,  creates new event, has ability to view attached media file
    * **alert/event administration feature** (backoffice) shows a selectable list of events, editable attributes of selected feature, show statistics?, approval/disapproval ability, event deletation