## Dynamic Action Plugin Attributes

If you have installed the optional **JK64 Report Google Map R1 Action** plugin, you can use it to add dynamic actions that manipulate map regions in a number of ways.

> These actions can alternatively be implemented using your own JavaScript code but it's easier (and more future-proof) to use the Dynamic Action plugin.

## Action

  This determines what action the dynamic action will perform on or with the map. Choose one of the following actions:

### Set Option

  This modifies an attribute on the map. The *value* to set the option to may be derived from the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

  The option you can set is one of:

> TODO: add documentation for each of the options

  * Clickable Icons
  * Control size
  * Disable default UI
  * Full Screen control
  * Gesture Handling
  * Heading
  * Keyboard shortcuts
  * Map Type control
  * Map Type
  * Maximum Zoom level
  * Minimum Zoom level
  * Restrict search to Country
  * Rotate control
  * Scale control
  * Street View Pegman control
  * Styles
  * Tilt
  * Zoom level
  * Zoom control

### Search map by Address

  This runs the [gotoAddress](https://github.com/jeffreykemp/jk64-plugin-reportmap/wiki/Plugin-API-Reference#gotoaddress) API for the address indicated by the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

### Get Address at Location

  This runs the [getAddressByPos](https://github.com/jeffreykemp/jk64-plugin-reportmap/wiki/Plugin-API-Reference#getaddressbypos) API for the lat/long indicated by the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

### Place Marker

  This runs the [gotoPosByString](https://github.com/jeffreykemp/jk64-plugin-reportmap/wiki/Plugin-API-Reference#gotoposbystring) API to put a pin on the map. The lat/long or address is derived from the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

### Go to Device Location

  This runs the [geolocate](https://github.com/jeffreykemp/jk64-plugin-reportmap/wiki/Plugin-API-Reference#geolocate) API to search for the user device's location using navigator.geolocation.getCurrentPosition, if possible (and allowed by the user).

### Fit Bounds

  This runs the [fitBounds](https://github.com/jeffreykemp/jk64-plugin-reportmap/wiki/Plugin-API-Reference#fitbounds) API for the lat/long bounds indicated by the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

  The value of a lat/long bounds must conform to the [LatLngBoundsLiteral](https://developers.google.com/maps/documentation/javascript/reference/coordinates#LatLngBoundsLiteral) object. If provided via JavaScript expression, the object should be composed as a JavaScript object literal, e.g. `{north:-10, south:-44, west:110, east:155}`. Otherwise, the value should be provided as a valid JSON string, e.g. `{"north":-10, "south":-44, "west":110, "east":155}`.

### Pan To

  This runs the [panToByString](https://github.com/jeffreykemp/jk64-plugin-reportmap/wiki/Plugin-API-Reference#pantobystring) API to pan the map to the lat/long given by the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

### Restrict to Bounds

  This restricts the map to the lat/long bounds given by the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

  The value of a lat/long bounds must conform to the [LatLngBoundsLiteral](https://developers.google.com/maps/documentation/javascript/reference/coordinates#LatLngBoundsLiteral) object. If provided via JavaScript expression, the object should be composed as a JavaScript object literal, e.g. `{north:-10, south:-44, west:110, east:155}`. Otherwise, the value should be provided as a valid JSON string, e.g. `{"north":-10, "south":-44, "west":110, "east":155}`.

  The user will be able to pan around the map as long as at least part of the bounds are shown somewhere in the region.

### Restrict to Bounds (strict mode)

  Same as Restrict to Bounds, but the user will not be able to pan the map to see anywhere outside the bounds set.

### Load GeoJSON

  This runs the [loadGeoJsonString](https://github.com/jeffreykemp/jk64-plugin-reportmap/wiki/Plugin-API-Reference#loadgeojsonstring) API to load a set of features specified in a GeoJSON object. The geoJson document is derived from the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

### Delete All Features

  This runs the [deleteAllFeatures](https://github.com/jeffreykemp/jk64-plugin-reportmap/wiki/Plugin-API-Reference#deleteallfeatures) API to remove all GeoJSON features from the map.

### Delete Selected Features

  This runs the [deleteSelectedFeatures](https://github.com/jeffreykemp/jk64-plugin-reportmap/wiki/Plugin-API-Reference#deleteselectedfeatures) API to remove any selected GeoJSON features from the map. The user can select one or more features by first clicking on them.

### Show Message

  This runs the [showMessage](https://github.com/jeffreykemp/jk64-plugin-reportmap/wiki/Plugin-API-Reference#showmessage) API to show a Warning/Error message. The message is shown in a light yellow box centered left in the viewing window. The message is derived from the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

### Hide Message

  This runs the [hideMessage](https://github.com/jeffreykemp/jk64-plugin-reportmap/wiki/Plugin-API-Reference#hidemessage) API to hide the Warning/Error message.

## Source Type

  Determine how the value needed by the action is to be derived.

### Triggering Element

  Get the value of the item that the dynamic action is triggered by.

### Page Item

  Get the value of some other item on the page.

### jQuery Selector

  Get the value of an object selected using a jQuery selector.

### JavaScript Expression

  Derive the value using a JavaScript expression.

### Static Value

  Provide a single static value. Substitution syntax is allowed, e.g. `&P1_ITEM.` - note that this is determined when the page is rendered on the server.

## Affected Elements

  Must be set to the map Region.