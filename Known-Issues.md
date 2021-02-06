## Javascript errors with two or more maps on the same page

When two or more map regions are rendered on the same page, depending on which visualisation or other options are chosen, one or more of the maps will not render correctly (or at all).

The browser console log will show errors like `"Uncaught TypeError: Cannot read property 'HeatmapLayer' of undefined"`.

This is caused by a limitation of the plugin: only one copy of the Google Maps API will be loaded on page load; the first map rendered on the page (in region order) will dictate which API options get loaded. If another map on the same page needs an option that was not loaded by the first map, they will fail.

The following options require API options loaded at page load, and may exhibit this issue:

* [Heatmap visualisation](https://github.com/jeffreykemp/jk64-plugin-reportmap/wiki/Plugin-Attributes-Reference#visualisation)
* [Drawing mode](https://github.com/jeffreykemp/jk64-plugin-reportmap/wiki/Plugin-Attributes-Reference#drawing-mode)
* [Language](https://github.com/jeffreykemp/jk64-plugin-reportmap/wiki/Plugin-Attributes-Reference#language)
* [Region](https://github.com/jeffreykemp/jk64-plugin-reportmap/wiki/Plugin-Attributes-Reference#region)

Workaround #1: What can work in some cases is to change the order that the map regions are rendered. This takes advantage of the fact that the first map region that is rendered dictates which API options get loaded; if other maps on the page don't conflict with the first, they will be able to re-use the same Google Maps API loaded by the first map.

Workaround #2: Add a selector (e.g. a select list, or checkboxes) that causes the page to only show one map at a time; when the user changes the value of the selector, reload the page so that the correct options for the desired map is loaded.

Workaround #3: Render each map in a separate page - e.g. in a popup page, or add navigation buttons or a menu to switch between different pages.