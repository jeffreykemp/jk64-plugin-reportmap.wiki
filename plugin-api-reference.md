The following javascript functions are supported. *[Planned for v1.0]*

Each function takes at minimum the opt_xxx object for the map region. It is recommended that the **Static ID** attribute be set on the reportmap region. This can then be used to derive the opt_xxx object. For example, if **Static ID** is "mymap", the opt_xxx object will be `opt_mymap`.

* **reportmap.gotoPos**

  Parse a string as a lat,long pair and put a pin at that location.

  Example: `reportmap.gotoPos(opt_mymap,"-24.8848,113.6566");`

* **reportmap.gotoAddress**

  Search the map for an address; if found, put a pin at that location and raise addressfound trigger.

  Example: `reportmap.gotoAddress(opt_mymap,"5 The Esplanade, Perth");`

* **reportmap.click**

  Search the report for a pin by its `id` value (as returned by the SQL query), and "click" it.

  Example: `reportmap.click(opt_mymap,"12345");`

* **reportmap.searchAddress**

  Search for the closest address to the given lat / long position and raise addressfound trigger.

  Example: `reportmap.searchAddress(opt_mymap,-24.8848,113.6566);`

* **reportmap.geolocate**

  Search for the user device's location if possible.

  Example: `reportmap.geolocate(opt_mymap);`
