You can set the **Geolocate** attribute to Yes to have the map automatically show the user's current location, but this may not always be desired.

Instead, you can have this occur at a later time (e.g. when the user clicks a "My Location" button) using the following javascript (this example assumes the region static ID is `mymap`):

    jk64reportmap_geolocate(opt_mymap);
    opt_mymap.map.setZoom(11);

This will smoothly pan the map to the user's current location (if known) and zoom to the specified zoom level.