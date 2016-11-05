By default the plugin sets the Map Type to "Road Map" and the user can select "Satellite" view if they wish. If you want to have a different view by default, you can add a dynamic action with the following attributes to change the type when the map is loaded:

* Event: **mapLoaded [JK64 Report Google Map]**
* True Action: **Execute Javascript Code**
* Code: `this.data.map.setMapTypeId(google.maps.MapTypeId.SATELLITE);`
* Fire On Page Load: **No**

The valid values for `MapTypeId` are:

* **HYBRID**	This map type displays a transparent layer of major streets on satellite images.
* **ROADMAP**	(default) This map type displays a normal street map.
* **SATELLITE**	This map type displays satellite images.
* **TERRAIN**	This map type displays maps with physical features such as terrain and vegetation.