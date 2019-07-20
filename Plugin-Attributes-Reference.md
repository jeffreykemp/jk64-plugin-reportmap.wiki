## INDEX

_Application-level Attributes_

* Google API Key
* No Address Results message
* Directions Not Found message
* Directions Zero Results message
* Min. Zoom
* Max. Zoom
* Maximum Records

_Region Attributes_

* Source - Location
* Source - Type
* Source - SQL Query
* Source - Page Items to Submit
* Advanced - Static ID

_Region Plugin Attributes_

* Min. Map Height
* Visualisation 
* Zoom Level on Click
* Option: Pan on click
* Option: Draggable
* Option: Pan Allowed
* Option: Zoom Allowed
* Initial Zoom Level
* Initial Map Center
* Restrict to Country code
* Map Style
* Dissipating (Heatmap)
* Opacity (Heatmap)
* Radius (Heatmap)
* Travel Mode (Directions)
* Optimize Waypoints (Directions)
* Default Map Type
* Gesture Handling
* Escape special characters
* Messages - No Data Found Message
* Advanced - Initialization JavaScript Code

-----

# Application-level Attributes

Set these in Shared Components / **Component Settings**. These attributes are applied to all instances of the plugin in the application.

* **Google API Key**

   Required. If you don't set this, you will get an error popup and a "NoApiKeys" error in the console log. Refer: https://developers.google.com/maps/documentation/javascript/get-api-key#get-an-api-key

* **No Address Results message**

   > PLANNED for v1.0

   Optional. Set this to override the default message to display if an address search returns no results.

* **Directions Not Found message**

   > PLANNED for v1.0

   Optional. Set this to override the default message to display if directions are requested for locations not found.

* **Directions Zero Results message**

   > PLANNED for v1.0

   Optional. Set this to override the default message to display if directions is unable to find a route between any of the origin, destination or intervening waypoints.

* **Min. Zoom**

   > PLANNED for v1.0

   Minimum Zoom Level - must be 0 to 23. Set to 0 to allow zooming out to entire world map.

* **Max. Zoom**

   > PLANNED for v1.0

   Maximum Zoom Level - 0 to 23. Set to blank to allow zooming in to show maximum detail.

* **Maximum Records**

  > PLANNED for v1.0

  Required. Maximum number of records to fetch from the SQL Query. Note that datasets that are very large (e.g. 10,000+) may perform poorly on the client's machine. The Heatmap option is leaner and can support larger datasets.

# Region Attributes

Set these on the plugin **Region**.

* Source - **Location**

  Set to Local Database (e.g. to use a SQL Query), Remote Database or Web Source.

* Source - **Type**

  If Local Database, set Type to **SQL Query** or **PL/SQL Function Body returning SQL Query**.

  > You *can* in theory use **Table/View** but you need to ensure that the columns returned are in exactly the right order, otherwise the plugin won't interpret the results correctly.

* Source - **SQL Query**

  The column order and data types must be exactly as the plugin expects. Refer to **[[SQL Query examples|SQL-query-examples]]** for more details.

* Source - **Page Items to Submit**

  Set to any page items if the SQL Query is dependent on any.

* Advanced - **Static ID**

  If left blank, the internal region ID will be used to generate the plugin. It is recommended to set this to a predictable value if you wish to interact with the plugin using custom JavaScript.

# Region Plugin Attributes

Set these on the plugin region **Attributes**.

* **Min. Map Height**

   Desired height (in pixels) of the map region. Note: the width will adjust according to the available area of the containing window.

* **Visualisation** 

   > PLANNED for v1.0

   Required. This controls how the data is presented on the map. Set to one of the following options:

   * **Pins**

      Show a pin for every data point. The pin may optionally use an alternative icon, or show a single-character label. Each pin can also have an information window showing text (most HTML allowed) when the user selects the pin.

   * **Marker Clustering**

      Show a pin for every data point. Cluster pins where many pins are very close together.

   * **Heatmap**

      Show the data as a heat map. Suitable for larger volume of data points. Note: a different query structure is required (i.e. no pin labels or icons are used).

   * **Directions**

      Show a route using the data points from the query. Directions can be shown for Driving, Walking, Bicycling or Public Transport. A pin will also be shown at each point.

     > PRE-REQUISITE: to use Directions you must enable the **Directions API** on your Google Cloud Platform project. Read "Getting started" at https://developers.google.com/maps/documentation/javascript/directions to enable the Directions API.

* **Zoom Level on Click**

   When the user clicks on a map marker, or adds a new marker, zoom the map to this level (0..23). Set to blank to not zoom on click.

   See also: **Pan on click** below.

* **Option: Pan on click**

    On by default. If set, when the user clicks on a pin the map will pan so the pin will be visible. Set off to stop this behaviour. NOTE: if you switch this off, you will almost certainly want to clear out Zoom Level on Click - otherwise when the user clicks a pin the map will zoom but not pan.

* **Option: Draggable**

    Allow user to move the pins around on the map. When a pin is moved, the markerDrag event is triggered (refer to [[Plugin Events Reference|Plugin-Events-Reference]]).

    > NOTE: The Draggable option does not work with the Directions visualisation.

* **Option: Pan Allowed**

    On by default. Set this to allow the user to pan (move) the map view to different points interactively. To fix the map to the starting location, switch this attribute off.

* **Option: Zoom Allowed**

    On by default. Set this to allow the user to zoom the map interactively. To fix the map to the initial zoom level, switch this attribute off.

* **Set Item Name to ID on Click**

   > REMOVED IN v1.0 - instead, use a dynamic action on the markerClick event - refer to [[Plugin Events Reference|Plugin-Events-Reference]]

   When the user clicks on a map marker, the corresponding ID from your data will be copied to this page item.

* **Synchronize with Item**

   > REMOVED in v1.0 - instead, use a dynamic action on change of the item that calls gotoPosByString - refer to [[Plugin API Reference|Plugin-API-Reference]]

   Position of the marker will be retrieved from and stored in this item as a Lat,Long value. Also, if the item value is changed, the marker will be moved on the map.

* **Marker Icon**

   > REMOVED in v1.0 - instead, specify an icon in the query for each pin

   URL to the icon to show for the marker. Leave blank for the default red Google pin.

* **Initial Zoom Level**

   > PLANNED for v1.0

   Initial zoom level (0..23) if no data is loaded. Default is 2. If data is loaded, this attribute has no effect.

* **Initial Map Center**

   Set the latitude and longitude as a pair of numbers, delimited by commas, to be used to position the map on page load, if no pin coordinates have been provided by the page item. Default is 0,0. If data is loaded, this attribute has no effect. Note: number values must be expressed using dot (.) as the decimal separator.

* **Circle Radius Item**

   > REMOVED in v1.0

   Set to an item which contains the distance (in Kilometres) to draw a circle around the click point. Leave blank to not draw a circle. If the item is changed, the circle will be updated. If you set this attribute, you must also set Synchronize with Item.

* **Pan on click**

   > MOVED in v1.0 to Options (see above)

   (default is Yes) If set on, when the user clicks on a pin the map will pan so the pin will be visible. Set off to stop this behaviour.

* **Geocode Item** [REMOVED IN v1.0 - use dynamic action instead]

   > REMOVED in v1.0 - instead, use a dynamic action on change of the item which calls gotoAddress - refer to [[Plugin API Reference|Plugin-API-Reference]]

   Set to a text item on the page (see example below). If the text item contains the name of a location or an address, a Google Maps Geocode search will be done and, if found, the map will be moved to that location and a pin shown.

* **Restrict to Country code**

  Used when performing an address search. Leave blank to allow geocoding to find any place on earth (see example below). Set to country code (see https://developers.google.com/public-data/docs/canonical/countries_csv for valid values) to restrict geocoder to that country. You can load a table of country codes in your application by running the [countries_data.sql](https://github.com/jeffreykemp/jk64-plugin-reportmap/blob/master/countries_data.sql) script.

* **Map Style**

   Change the default map style. You can generate your own map styles with [this tool](http://gmaps-samples-v3.googlecode.com/svn/trunk/styledmaps/wizard/index.html) or copy one from a site like <https://snazzymaps.com/>.

* **Dissipating** (Heatmap)

   > PLANNED for v1.0

   Only applicable if **Visualisation** is **Heatmap**. Specifies whether heatmaps dissipate on zoom. Yes means the radius of influence of a data point is specified by the radius option only. When dissipating is disabled, the radius option is interpreted as a radius at zoom level 0. Default is No.

* **Opacity** (Heatmap)

   > PLANNED for v1.0

   Only applicable if **Visualisation** is **Heatmap**. The opacity of the heatmap, expressed as a number between 0 and 1. Default is 0.6.

* **Radius** (Heatmap)

   > PLANNED for v1.0

   Only applicable if **Visualisation** is **Heatmap**. The radius of influence for each data point, in pixels. Default is 5 pixels.

* **Address Item**

   > REMOVED IN v1.0 - use dynamic action instead which calls getAddress - refer to [[Plugin API Reference|Plugin-API-Reference]]

   When the user clicks a point on the map, a Google Maps reverse geocode will be executed and the first result (usually the address) will be copied to the item you specify here (see example below).

* **Geolocate**

   > REMOVED IN v1.0 - use dynamic action instead which calls geocode - refer to [[Plugin API Reference|Plugin-API-Reference]]

   If set to Yes, on load the map will attempt to determine the user's location (it will probably ask the user for permission first) and pan to that location. If successful, the **geolocate** event will be triggered. For example, you could then put a marker at that location with some Dynamic Action javascript, e.g.: (assuming your region static id is `mymap`).

   ````
   var mkr = new google.maps.Marker({
     map: this.data.map,
     position: {lat:this.data.lat, lng:this.data.lng},
     title: "Your Location"});
   ````

* **Geolocate Zoom**

   > REMOVED in v1.0

   If Geolocate is Yes, if the map is able to determine the user's location it will zoom to this level.

* **Travel Mode** (Directions)

   Only applicable if **Visualisation** is set to "Directions". Select the mode of transport when showing directions. Possible values include Driving (default), Walking, Bicycling, and Transit (public transport).

* **Directions Origin Item** - [REMOVED IN v1.0 - use [[showDirections API|Plugin-API-Reference]] instead] page item that will hold the address or lat,lng of the Origin location.
* **Directions Destination Item** - [REMOVED IN v1.0 - use [[showDirections API|Plugin-API-Reference]] instead] page item that will hold the address or lat,lng of the Destination location.
* **Show Calculated Distance** [REMOVED IN v1.0 - use dynamic action on [[directions event|Plugin-Events-Reference]] instead] - (optional) page item that will be set to the calculated distance (in metres).
* **Show Calculated Duration** [REMOVED IN v1.0 - use dynamic action on [[directions event|Plugin-Events-Reference]] instead] - (optional) page item that will be set to the calculated duration (in seconds).

* **Optimize Waypoints** (Directions)

  Only applicable if **Visualisation** is **Directions**. If set to Yes, the intermediate waypoints may be reordered to reduce cost. Default is No (waypoint order is retained).

* **Attribute1**

    > REMOVED IN v1.0 - use label column in SQL query instead

    Normally, all flex fields are added as data items attached to each pin. If Attribute1 is set to "Label", however, the first flex field from the report query will instead be used to render a label on each pin. The string will be truncated to 1 character.

* **Default Map Type**

    Initial map type shown on page load. The user may change the map type.

    * **Roadmap** (default)
    * **Satellite**
    * **Hybrid**
    * **Terrain**

* **Zoom enabled**

   > MOVED in v1.0 to Options (see above)

   By default, the plugin allows the user to zoom the map interactively. To fix the map to the initial zoom level, set this attribute to a PL/SQL expression that evaluates to FALSE.

* **Pan enabled**

   > MOVED in v1.0 to Options (see above)

   By default, the plugin allows the user to pan (move) the map view to different points interactively. To fix the map to the starting location, set this attribute to a PL/SQL expression that evaluates to FALSE.

* **Gesture Handling**

   This attribute allows you to select how the map responds to touch gestures on a mobile device. Mobile web users often get frustrated when trying to scroll the page, but an embedded map captures their swipe and pans the map instead. This can even lead to users getting stuck on the map and having to reload the page in order to get back to the rest of the page.
This option allows you to make scrolling more intuitive and less frustrating map interaction experience on mobile browsers. This may be set to one of the following values:

  * "cooperative": Two-finger touch gestures pan and zoom the map, as do all mouse gestures. One-finger touch gestures are ignored by the map. In this mode, the map cooperates with the page, so that one-finger touch gestures can pan the page.
  * "greedy": All touch gestures pan or zoom the map.
  * "none": The map cannot be panned or zoomed by user gestures.
  * "auto" (default): Gesture handling is automatically set to either cooperative or greedy, depending on whether the page is scrollable or not (defined by a comparison of the page body dimensions and the window dimensions).
  
  If the page is scrollable, "auto" sets the gesture handling mode to cooperative.
  If the page is not scrollable, "auto" sets the gesture handling to greedy.
  If the map is in an iFrame, "auto" sets the gesture handling to cooperative because the API can't determine whether the page is scrollable.

* **Escape special characters**

   > PLANNED for v1.0

   This is relevant only to the "flex fields", if supplied in the SQL Query. By default any special characters (such as < and >) will be escaped prior to sending to the client, in order to protect against XSS attacks and to allow the original data to be rendered exactly as entered. To disable this escaping, set this attribute to No.

* **Number of Rows**

   > REMOVED in v1.0

   Set this to the maximum number of records you want the plugin to fetch from your query. Make sure to set it to a reasonable number for your expected dataset size.

   For most cases, note that datasets that are very large (e.g. 1,000+) may perform poorly on the client's machine. However, if you use the Heatmap option this supports much larger datasets (because it sends minimal data to the client) of 10,000+ datapoints.

* Messages - **No Data Found Message**

   Set this to customise the message shown in a popup InfoWindow if the SQL Query returns no rows.

* Advanced - **Initialization JavaScript Code**

   > PLANNED for v1.0

   Set this to run additional javascript code when the Google Map object has been instantiated but before the data is loaded. Use `this.map` to refer to the Google Map object. For example, to hide most of the default UI elements that Google Maps renders on the map:

   ````
   this.map.setOptions({"disableDefaultUI":true});
   ````

   > Note: since this code is run *before* the map data is loaded, some things you might do here will have no effect, e.g. if you set the map position or zoom level, when the map data is loaded the map will most likely be moved and zoomed accordingly. To have something run *after* the map data is loaded, use a dynamic action on the mapLoaded event - refer to [[Plugin Events Reference|Plugin-Events-Reference]].

-----

## Geocode Search

In this example, we have a Country list (which is used to set the **Country** attribute), a Search field (which is set on the **Geocode Item** attribute) and an Address item (which is set on the **Address Item** attribute).

![](https://raw.githubusercontent.com/jeffreykemp/jk64-plugin-reportmap/master/src/plugin-reportmap-search.PNG)

If the user enters an address or location in the Search field, the map will pan to and zoom to the selected location. If Country was set, the search will be limited to that country (Note: the Country field refreshes the page on change). If the user clicks on the map, the (closest) address will be copied into the Address field.