> **Deprecated: this tip is no longer relevant** - v0.8 of the plugin has a "Default Map Type" attribute. The following tip is preserved for interest's sake, and to show how other customisations of this type may be done.

***

_By default the plugin sets the Map Type to "Road Map" and the user can select "Satellite" view if they wish. /If you want to have a different view by default, you can add a dynamic action with the following attributes to change the type when the map is loaded:/_

* Event: **mapLoaded [JK64 Report Google Map]**
* True Action: **Execute Javascript Code**
* Code: `this.data.map.setMapTypeId(google.maps.MapTypeId.SATELLITE);`
* Fire On Page Load: **No**