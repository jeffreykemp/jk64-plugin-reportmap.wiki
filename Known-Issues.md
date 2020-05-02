# Known Issues

## Multiple maps on same page with different options

  In most cases, it is perfectly fine to have multiple instances of the plugin on the same page. The Google Maps API, however, will only be loaded once for the page.

  The following options will be set according to the first instance of the plugin on the page, so if other instances of the plugin on the same page have a different value for any of these options, they will probably not work as expected:
  
  * Visualisation
  * Drawing Mode (on or off)
  * Language
  * Region

  Workaround: build your maps that require different options on separate pages in your application.

  Other options not listed above may safely be set differently on each instance of the plugin and they should work as expected. Each map instance will work independently.