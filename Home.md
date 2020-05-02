### Welcome to the JK64 Report Google Map wiki

This region plugin for Oracle Application Express renders a Google Map, showing a number of pins based on a query you supply with Latitude, Longitude, Name (pin hovertext), and unique id.

## Plugin Reference

* [[SQL Query examples|SQL-query-examples]]
* [[Plugin Attributes|plugin-attributes-reference]]
* [[Plugin Events|plugin-events-reference]]
* [[Plugin API|plugin-api-reference]]
* [[Upgrading from an earlier version|Upgrading]]

## Release 1.1
* Status: [Released Feb 2020](https://github.com/jeffreykemp/jk64-plugin-reportmap/releases/latest)
* Plugin Name: **JK64 Report Google Map R1**
* Internal Name: **COM.JK64.REPORT_GOOGLE_MAP_R1**

## Known Issues

* Multiple maps on same page with different options

  In most cases, it is perfectly fine to have multiple instances of the plugin on the same page. The Google Maps API, however, will only be loaded once. The following options will be set according to the first instance of the plugin on the page, so if subsequent instances have a different value set, they will probably not work as expected.
  
  * Visualisation
  * Drawing Mode (on or off)
  * Language
  * Region

## Useful external links:

* [Google Maps JavaScript API Reference](https://developers.google.com/maps/documentation/javascript/reference)
* [Get your Google API Key](https://developers.google.com/maps/documentation/javascript/get-api-key#get-an-api-key)
* [Make your own Map Styles](https://mapstyle.withgoogle.com/)
* [Snazzy Map Styles](https://snazzymaps.com/)
* [apex.world](https://apex.world)
* [apex.oracle.com](https://apex.oracle.com)