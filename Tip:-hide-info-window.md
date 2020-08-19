When a user clicks a pin that has associated Information text, an info window pops up. If they click elsewhere on the map or on another pin, the window is removed.

To remove the info window programmatically, execute the following javascript:

    var m = $("#map_mymap").reportmap("instance");
    if (m.infoWindow) m.infoWindow.close();

(replace `mymap` with the Static ID of your map region).