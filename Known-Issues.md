# Known Issues

* Multiple maps on same page with different options

  In most cases, it is perfectly fine to have multiple instances of the plugin on the same page. The Google Maps API, however, will only be loaded once.

  The following options will be set according to the first instance of the plugin on the page, so if subsequent instances have a different value set, they will probably not work as expected:
  
  * Visualisation
  * Drawing Mode (on or off)
  * Language
  * Region

  In general, other options may be set differently on each instance of the plugin and they should work as expected.