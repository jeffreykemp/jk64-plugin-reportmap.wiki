## Dynamic Action Plugin Attributes

If you have installed the optional **JK64 Report Google Map R1 Action** plugin, you can use it to add dynamic actions that manipulate map regions in a number of ways.

> These actions can alternatively be implemented using your own JavaScript code but it's easier (and more future-proof) to use the Dynamic Action plugin.

## Action

  This determines what action the dynamic action will perform on or with the map. Choose one of the following actions:

### Set Option

  This modifies an attribute on the map. The *value* to set the option to may be derived from the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

  The option you can set is one of:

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

  This runs the [gotoAddress] API for the address indicated by the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

### Get Address at Location

  This runs the [getAddressByPos] API for the lat/long indicated by the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

### Place Marker

  This runs the [gotoPosByString] API for the lat/long or address indicated by the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

### Go to Device Location

  This runs the [geolocate] API.

### Fit Bounds

  This runs the [fitBounds] API for the lat/long bounds indicated by the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

  The value of a lat/long bounds must conform to the [LatLngBoundsLiteral](https://developers.google.com/maps/documentation/javascript/reference/coordinates#LatLngBoundsLiteral) object, e.g. `{north:-10, south:-44, west:110, east:155}`.

### Pan To

  This runs the [panTo] API for the lat/long indicated by the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

### Restrict to bounds

  This runs the [restrictTo] API for the lat/long bounds indicated by the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

  The value of a lat/long bounds must conform to the [LatLngBoundsLiteral](https://developers.google.com/maps/documentation/javascript/reference/coordinates#LatLngBoundsLiteral) object, e.g. `{north:-10, south:-44, west:110, east:155}`.

### Restrict to bounds (strict mode)

  This runs the [restrictToStrict] API for the lat/long bounds indicated by the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

  The value of a lat/long bounds must conform to the [LatLngBoundsLiteral](https://developers.google.com/maps/documentation/javascript/reference/coordinates#LatLngBoundsLiteral) object, e.g. `{north:-10, south:-44, west:110, east:155}`.

### Load GeoJSON

  This runs the [loadGeoJsonString] API for the geoJson document given by the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

### Delete All Features

  This runs the [deleteAllFeatures] API.

### Delete Selected Features

  This runs the [deleteSelectedFeatures] API.

### Show Message

  This runs the [showMessage] API for the message given by the triggering element (e.g. an item on the page), a specified item on the page, a static value, a JavaScript expression, or jQuery selector.

### Hide Message

  This runs the [hideMessage] API.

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