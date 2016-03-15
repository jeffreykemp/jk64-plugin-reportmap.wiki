# Add a Layer to a map

This overlays the Google Maps **Traffic Layer** or **Transit Layer** on the map, e.g. red lines where traffic is currently heavy, and/or the public transport routes.

## Pre-requisites:

* You have installed plugin **region_type_plugin_com_jk64_report_google_map v0.4** *(yet to be released)* to the application
* You have set a valid Google API Key

## Instructions:

1. Add a **JK64 Report Google Map** plugin region to a page

2. Give the region a static id, e.g. `mymap`

3. Add a Dynamic Action to the region

   Event = **mapLoaded [JK64 Report Google Map]**

   Selection Type = **Region**

   Region = (your map region)

4. Add a True Action

   Action = **Execute Javascript Code**

   Code (for traffic layer) =

           var lyr = new google.maps.TrafficLayer();
           lyr.setMap(this.data.map);

   Code (for transit layer) =

           var lyr = new google.maps.TransitLayer();
           lyr.setMap(this.data.map);

   Fire On Page Load = **No**