If you have installed the optional **JK64 Report Google Map R1 Show Directions** plugin, you can use it to add a dynamic action that requests directions and illustrates them on the map.

> Directions can alternatively be requested using your own JavaScript code but it's easier (and more future-proof) to use the Dynamic Action plugin.

  * [Source Type](#source-type)
    * [Page Item](#page-item)
    * [jQuery Selector](#jquery-selector)
    * [JavaScript Expression](#javascript-expression)
    * [Static Value](#static-value)
  * [Affected Elements](#affected-elements)

----

# Source Type

  Determines how the parameters for the Directions are derived - whether to take the values from items on the page, or to base them on a JavaScript expression, or to take them from items based on jQuery selectors, or to specify the Values directly (i.e. static value or based on a substitution string). All three parameters (Origin, Destination, and Travel Mode) must be provided using the same means - i.e. three page items, three expressions, etc.

## Page Item - Origin / Destination

  Specify the page item to provide the Origin or Destination point. The value will be used to search for a location - they may be a Latitude,Longitude pair, or a street address.

## jQuery Selector - Origin / Destination

  Specify the jQuery selector to identify the Origin or Destination point. The value will be used to search for a location - they may be a Latitude,Longitude pair, or a street address.

## JavaScript Expression - Origin / Destination

  Specify the JavaScript expression to use to find the Origin or Destination point. The value will be used to search for a location - they may be a Latitude,Longitude pair, or a street address.

## Static Value - Origin / Destination

  Enter the value to be used to find the Origin or Destination point. Substitution syntax allowed. The value will be used to search for a location - they may be a Latitude,Longitude pair, or a street address.

## Travel Mode - Page Item / jQuery Selector / JavaScript Expression / Static Value

  Specify how to derive the Travel Mode. The value must resolve to one of the following values (uppercase): DRIVING, WALKING, BICYCLING, or TRANSIT

# Affected Elements

  Must be set to the JK64 Google Map Plugin region.