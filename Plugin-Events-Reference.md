### Plugin Events

You can add Dynamic Actions to respond to various events from the map.

* **mapClick**

  This fires when the user clicks in the free area of the map. The event has the following attributes accessible via Javascript:

  * `this.data.map` = the Google Map object
  * `this.data.lat` = the Latitude of the point where the user clicked
  * `this.data.lng` = the Longitude of the point where the user clicked

* **mapLoaded**

  This fires after the map has been initialised. The event has just the one attribute accessible via Javascript:

  * `this.data.map` = the Google Map object

* **markerClick**

  This fires when the user clicks on one of the report markers that were shown on the map. The event has the following attributes accessible via Javascript:

  * `this.data.map` = the Google Map object
  * `this.data.id` = the value of the `id` column from the SQL Query
  * `this.data.name` = the value of the `name` column from the SQL Query
  * `this.data.lat` = the Latitude of the marker location
  * `this.data.lng` = the Longitude of the marker location
  * `this.data.attr01`..`this.data.attr10` = additional flex fields from the SQL query (`col01`..`col10`)

* **geolocate**

  This fires if the geolocate option is on and the user's current location was able to be determined. The event provides the following attributes accessible via Javascript:

  * `this.data.map` = the Google Map object
  * `this.data.lat` = the approximate Latitude of the user's current location
  * `this.data.lng` = the approximate Longitude of the user's current location

* **addressFound** (available in v0.7)

  This fires if the user enters an address, and a geocode result is found. The event provides the following attributes accessible via Javascript:

  * `this.data.map` = the Google Map object
  * `this.data.lat` = the Latitude of the address location
  * `this.data.lng` = the Longitude of the address location
  * `formatted_address` = a string containing the human-readable address of this location
  * `partial_match` = TRUE if the geocoder did not return an exact match for the original request, though it was able to match part of the requested address
  * `address_components` = an array of [GeocoderAddressComponents](https://developers.google.com/maps/documentation/javascript/reference#GeocoderAddressComponent), each with `long_name`, `short_name`, and an array of `types`.