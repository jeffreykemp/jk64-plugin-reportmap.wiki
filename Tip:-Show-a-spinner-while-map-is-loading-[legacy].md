> This is a built-in option in Version 1.2. For earlier versions, follow the instructions below.

# Show a spinner while map is loading (Version 1.1 or earlier)

If your map has a lot of data to load, the map will show for a while but will not show any pins until all the data has been loaded - which might lead the user to think that it has crashed.

To alleviate this issue it is helpful to show a "spinner" which indicates to the user that the map is still loading. To implement this, follow these steps:

1. Add a static ID to the map region, e.g. `mymap`.

2. In the page attribute **Function and Global Variable Declaration**, add the following code:

       var mymap_spinner;

3. In the page attribute **Execute when Page Loads**, add the following code:

       mymap_spinner = apex.util.showSpinner($("#mymap"));

4. On the map region, add a Dynamic Action with the following properties:

   * Event = **mapLoaded [JK64 Report Google Map R1]**

   * Action = **Execute JavaScript Code**

   * Selection Type = **Region**

   * Region = (your map region)

   * Code:

         mymap_spinner.remove();

   (ensure **Fire on Initialization** is **No**)