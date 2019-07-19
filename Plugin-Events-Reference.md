### Plugin Events

You can add Dynamic Actions to respond to various events from the map.

* addressFound
* directions *[planned for v1.0]*
* geolocate
* mapClick
* mapLoaded
* markerClick
* markerDrag *[planned for v1.0]*

*NOTE:* make sure to set **Fire on Initialization** to **No** on the Action for your dynamic actions; otherwise you'll get javascript errors like "Cannot read property 'lat' of undefined TypeError: Cannot read property 'lat' of undefined".

* **addressFound**

  This fires if the user enters an address, or clicks the map, and a geocode result is found. The event provides the following attributes accessible via Javascript:

  * `this.data.map` = the Google Map object
  * `this.data.lat` = the Latitude of the address location
  * `this.data.lng` = the Longitude of the address location
  * `this.data.result` = the [GeocoderResult](https://developers.google.com/maps/documentation/javascript/reference#GeocoderResult) - this will be an object comprising the following attributes, among others:
    * `address_components` - an array of [GeocoderAddressComponent](https://developers.google.com/maps/documentation/javascript/reference#GeocoderAddressComponent), each consisting of an array of types (usually the first one is the most useful, e.g. "street_number"), a `short_name` and a `long_name`.
    * `formatted_address` - the formatted address string (copied into Address Item)

  Note: if you are using version 0.9.1 or earlier, you only get `this.data.formatted_address`. After upgrading, change any existing code to use `this.data.result.formatted_address` instead.

  Refer to the bottom of this page for some sample code for interpreting `this.data.result.address_components`.

* **directions**

  > PLANNED for v1.0

  This fires if directions are shown. The event provides the following attributes accessible via Javascript:

  * `this.data.map` = the Google Map object
  * `this.data.distance` = total estimated distance, in metres
  * `this.data.duration` = total estimated travel time, in seconds
  * `this.data.legs` = number of legs (hops) in the journey

* **geolocate**

  This fires if the geolocate option is on and the user's current location was able to be determined. The event provides the following attributes accessible via Javascript:

  * `this.data.map` = the Google Map object
  * `this.data.lat` = the approximate Latitude of the user's current location
  * `this.data.lng` = the approximate Longitude of the user's current location

* **mapClick**

  This fires when the user clicks in the free area of the map. The event has the following attributes accessible via Javascript:

  * `this.data.map` = the Google Map object
  * `this.data.lat` = the Latitude of the point where the user clicked
  * `this.data.lng` = the Longitude of the point where the user clicked

* **mapLoaded**

  This fires after the map has been initialised and the data loaded. The event has just the one attribute accessible via Javascript:

  * `this.data.map` = the Google Map object

  > If you need some code to run *before* the map data is loaded, use the Javascript Initialisation attribute on the region. Refer to [[Plugin Attributes Reference|Plugin-Attributes-Reference]]

* **markerClick**

  This fires when the user clicks on one of the report markers that were shown on the map. The event has the following attributes accessible via Javascript:

  * `this.data.map` = the Google Map object
  * `this.data.id` = the value of the `id` column from the SQL Query
  * `this.data.name` = the value of the `name` column from the SQL Query
  * `this.data.lat` = the Latitude of the marker location
  * `this.data.lng` = the Longitude of the marker location
  * `this.data.attr01`..`this.data.attr10` = additional flex fields from the SQL query, if provided

  >  Note: if the Draggable option is set, the lat/lng will be the marker's current location, not necessarily its original location.

* **markerDrag**

  > PLANNED for v1.0

  Only applicable if the Draggable option is switched on. This fires after the user drags one of the report markers to another location on the amp. The event has the following attributes accessible via Javascript:

  * `this.data.map` = the Google Map object
  * `this.data.id` = the value of the `id` column from the SQL Query
  * `this.data.name` = the value of the `name` column from the SQL Query
  * `this.data.lat` = the Latitude of the new marker location
  * `this.data.lng` = the Longitude of the new marker location
  * `this.data.attr01`..`this.data.attr10` = additional flex fields from the SQL query, if provided

-----

**this.data.result.address_components**

The following javascript could be put in a dynamic action which would search for certain desired components from the address and put them in items on the page:
```
var components = this.data.result.address_components;

for (i=0; i<components.length; i++) {

  switch (components[i].types[0]) {
  case "street_number" :
    $s("P1_STREET_NUMBER", components[i].short_name);
    break;
  case "route" :
    $s("P1_STREET_NAME", components[i].short_name);
    break;
  case "locality" :
    $s("P1_LOCALITY", components[i].short_name);
    break;
  case "administrative_area_level_1" :
    $s("P1_STATE", components[i].short_name);
    $s("P1_STATE_NAME", components[i].long_name);
    break;
  case "country" :
    $s("P1_COUNTRY", components[i].short_name);
    $s("P1_COUNTRY_NAME", components[i].long_name);
    break;
  case "postal_code" :
    $s("P1_POSTCODE", components[i].short_name);
    break;
  }

}
```

   The various values that may be found in `types` may be found here: https://developers.google.com/maps/documentation/geocoding/start#Types