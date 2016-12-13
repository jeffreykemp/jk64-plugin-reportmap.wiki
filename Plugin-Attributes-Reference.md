## Application-level Attributes

* **Google API Key**

   Optional. If you don't set this, you may get a "Google Maps API warning: NoApiKeys" warning in the console log. You can add this later if required. Refer: https://developers.google.com/maps/documentation/javascript/get-api-key#get-an-api-key

## Component-level Attributes

* **SQL Query** - refer to [[SQL Query examples|SQL-query-examples]]

* **Min. Map Height**

   Desired height (in pixels) of the map region. Note: the width will adjust according to the available area of the containing window.

* **Set Item Name to ID on Click**

   When the user clicks on a map marker, the corresponding ID from your data will be copied to this page item.

* **Zoom Level on Click**

   When the user clicks on a map marker, or adds a new marker, zoom the map to this level. Set to blank to not zoom on click.

* **Synchronize with Item**

   Position of the marker will be retrieved from and stored in this item as a Lat,Long value. Also, if the item value is changed, the marker will be moved on the map.

* **Marker Icon**

   URL to the icon to show for the marker. Leave blank for the default red Google pin.

* **Initial Map Position**

   Set the latitude and longitude as a pair of numbers to be used to position the map on page load, if no pin coordinates have been provided by the page item.

* **Circle Radius Item**

   Set to an item which contains the distance (in Kilometres) to draw a circle around the click point. Leave blank to not draw a circle. If the item is changed, the circle will be updated. If you set this attribute, you must also set Synchronize with Item.

* **Geocode Item**

   Set to a text item on the page (see example below). If the text item contains the name of a location or an address, a Google Maps Geocode search will be done and, if found, the map will be moved to that location and a pin shown. NOTE: requires a Google API key to be set at the application level.

   * **Restrict to Country code** - Leave blank to allow geocoding to find any place on earth (see example below). Set to country code (see https://developers.google.com/public-data/docs/canonical/countries_csv for valid values) to restrict geocoder to that country. You can load a table of country codes in your application by running the [countries_data.sql](https://github.com/jeffreykemp/jk64-plugin-reportmap/blob/master/countries_data.sql) script.

* **Map Style**

   Change the default map style. You can generate your own map styles with [this tool](http://gmaps-samples-v3.googlecode.com/svn/trunk/styledmaps/wizard/index.html) or copy one from a site like <https://snazzymaps.com/>.

* **Address Item**

   When the user clicks a point on the map, a Google Maps reverse geocode will be executed and the first result (usually the address) will be copied to the item you specify here (see example below). Google API Key required.

* **Geolocate**

   If set to Yes, on load the map will attempt to determine the user's location (it will probably ask the user for permission first) and pan to that location. If successful, the **geolocate** event will be triggered. For example, you could then put a marker at that location with some Dynamic Action javascript, e.g.: (assuming your region static id is `mymap`).

        var mkr = new google.maps.Marker({
          map: this.data.map,
          position: {lat:this.data.lat,lng:this.data.lng},
          title: "Your Location"});

   * **Geolocate Zoom** - If Geolocate is Yes, if the map is able to determine the user's location it will zoom to this level.

* **Directions**

   If set, this specifies the mode of transport to show Directions between two locations. Possible values include Driving, Walking, Bicycling, and Transit (public transport). In addition, two directions modes may be selected: simple (origin to destination) or route (via waypoints supplied by the report query). Only works if you set the Google API Key. If this is set, the following options become available:

   * **Directions Origin Item** - (required for simple mode) page item that will hold the address or lat,lng of the Origin location.
   * **Directions Destination Item** - (required for simple mode) page item that will hold the address or lat,lng of the Destination location.
   * **Show Calculated Distance** - (optional) page item that will be set to the calculated distance (in metres).
   * **Show Calculated Duration** - (optional) page item that will be set to the calculated duration (in seconds).
   * **Optimize Waypoints** - if set to Yes, the intermediate waypoints may be reordered to reduce cost. Default is No (waypoint order is retained).

* **Attribute1**

    Normally, all flex fields are added as data items attached to each pin.
    If Attributge1 is set to "Label", however, the first flex field from the report query will instead be used to render a label on each pin. The string will be truncated to 1 character.

* **Default Map Type**

    Initial map type shown on page load. The user may change the map type.

    * **Roadmap** (default)
    * **Satellite**
    * **Hybrid**
    * **Terrain**

* **Number of Rows**

   Set this to the maximum number of records you want the plugin to fetch from your query. Make sure to set it to a reasonable number for your expected dataset size.

* **No Data Found Message**

   Set this to customise the message shown in a popup InfoWindow if the SQL Query returns no rows.

## Geocode Search

In this example, we have a Country list (which is used to set the **Country** attribute), a Search field (which is set on the **Geocode Item** attribute) and an Address item (which is set on the **Address Item** attribute).

![](https://raw.githubusercontent.com/jeffreykemp/jk64-plugin-reportmap/master/src/plugin-reportmap-search.PNG)

If the user enters an address or location in the Search field, the map will pan to and zoom to the selected location. If Country was set, the search will be limited to that country (Note: the Country field refreshes the page on change). If the user clicks on the map, the (closest) address will be copied into the Address field.