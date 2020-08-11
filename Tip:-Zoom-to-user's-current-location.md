# Zoom to user's current location

You can set the **Geolocate** attribute to Yes to have the map automatically show the user's current location, but this may not always be desired.

Instead, you can have this occur at a later time (e.g. when the user clicks a "My Location" button) using either of the following methods:

1. **Method #1: use the action plugin**

   This is the simplest method. You need to have installed the **JK64 Google Map R1 Action** plugin.

   Add a dynamic action to execute two actions, both using the **JK64 Google Map R1 Action** plugin.

   On the first action, set the Action to **Go to Device Location** (geolocate).

   On the second action, set:   
   * Action = **Set Option**
   * Option = **Zoom level**
   * Source Type = **Static Value**
   * Value = `15`

2. **Method #2: use custom javascript**

   Add a dynamic action to execute the following javascript (this example assumes the region static ID is `mymap`):

       $("#map_mymap").reportmap("geolocate");
       $("#map_mymap").reportmap("instance").map.setZoom(15);

This will smoothly pan the map to the user's current location (if known) and zoom to the specified zoom level.

> **PRE-REQUISITE:** to use Geocoding you must enable the **Geocoding API** on your Google Cloud Platform project. Read "Getting started" at https://developers.google.com/maps/documentation/javascript/geocoding to enable the Geocoding API.

> If you are on APEX 5.1 or earlier, the call to "instance" will probably fail. Refer to https://github.com/jeffreykemp/jk64-plugin-reportmap/wiki/Plugin-API-Reference under "google.maps.Map instance" for alternative code.