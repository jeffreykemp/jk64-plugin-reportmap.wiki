The default marker is drawn with the default red pin with a dot, i.e.:

![Google default red pin](https://mt.googleapis.com/vt/icon/name=icons/spotlight/spotlight-poi.png)
`https://mt.googleapis.com/vt/icon/name=icons/spotlight/spotlight-poi.png`

This can be changed for each pin by supplying an absolute URL to an icon. The URL may be to an image uploaded in your Static Application Files, on your web server, or from elsewhere. To reduce the volume of data loaded via the query, you may set a single "base path" to be used for all the icons, so that the query only needs to specify the filename.

For more customisation, you may instead supply a JavaScript function that modifies each marker in almost any way you like, using whatever logic you require. For example, you might change the colour, icon image, or opacity of each marker depending on what data it represents. For more details on the structure of the marker icon object, refer to the [Google Maps API - Marker Icon](https://developers.google.com/maps/documentation/javascript/reference/marker#Icon).

There is a Google API that generates icons with a number of options that can be adjusted. The url looks like this and you can adjust the parameters to adjust the look and content of the icon:

![](https://mts.googleapis.com/vt/icon/name=icons/spotlight/spotlight-waypoint-a.png&text=Z&psize=11&font=fonts/Roboto-Regular.ttf&color=ff333333&ax=44&ay=48&scale=1)

    https://mt.googleapis.com/vt/icon/name=icons/spotlight/spotlight-waypoint-a.png
        &text=Z
        &psize=11
        &font=fonts/Roboto-Regular.ttf
        &color=ff333333
        &ax=44
        &ay=48
        &scale=1

![](https://mt.googleapis.com/vt/icon/name=icons/spotlight/spotlight-waypoint-b.png) `https://mt.googleapis.com/vt/icon/name=icons/spotlight/spotlight-waypoint-b.png`

![](https://mt.googleapis.com/vt/icon/name=icons/spotlight/spotlight-waypoint-blue.png) `https://mt.googleapis.com/vt/icon/name=icons/spotlight/spotlight-waypoint-blue.png`

![](https://mt.googleapis.com/vt/icon/name=icons/spotlight/spotlight-waypoint-a.png&ax=44&ay=48&scale=0.5) `https://mt.googleapis.com/vt/icon/name=icons/spotlight/spotlight-waypoint-a.png&ax=44&ay=48&scale=0.5`

![](https://mt.googleapis.com/vt/icon/name=icons/spotlight/spotlight-waypoint-a.png&ax=44&ay=48&scale=1.5) `https://mt.googleapis.com/vt/icon/name=icons/spotlight/spotlight-waypoint-a.png&ax=44&ay=48&scale=1.5`

Note that the plugin gives an easier way of supplying a single letter or number to show in the pin, via the `label` column in your query.

The following are some icons useful for maps. Their availability is not guaranteed so if you are relying on a particular icon you should upload it to your instance instead of referring to these sources directly.

> Examine the source of this page to see the URLs used for these examples. **Make sure to use the URL listed in the `data-canonical-src` attribute**, *not* the img src (because that's just a cache built by github).

## `https://maps.google.com/mapfiles/ms/icons/`

![blue-dot.png](https://maps.google.com/mapfiles/ms/icons/blue-dot.png)
![green-dot.png](https://maps.google.com/mapfiles/ms/icons/green-dot.png)
![ltblue-dot.png](https://maps.google.com/mapfiles/ms/icons/ltblue-dot.png)
![orange-dot.png](https://maps.google.com/mapfiles/ms/icons/orange-dot.png)
![pink-dot.png](https://maps.google.com/mapfiles/ms/icons/pink-dot.png)
![purple-dot.png](https://maps.google.com/mapfiles/ms/icons/purple-dot.png)
![red-dot.png](https://maps.google.com/mapfiles/ms/icons/red-dot.png)
![yellow-dot.png](https://maps.google.com/mapfiles/ms/icons/yellow-dot.png)
![blue-pushpin.png](https://maps.google.com/mapfiles/ms/icons/blue-pushpin.png)
![grn-pushpin.png](https://maps.google.com/mapfiles/ms/icons/grn-pushpin.png)
![ltblu-pushpin.png](https://maps.google.com/mapfiles/ms/icons/ltblu-pushpin.png)
![pink-pushpin.png](https://maps.google.com/mapfiles/ms/icons/pink-pushpin.png)
![purple-pushpin.png](https://maps.google.com/mapfiles/ms/icons/purple-pushpin.png)
![red-pushpin.png](https://maps.google.com/mapfiles/ms/icons/red-pushpin.png)
![ylw-pushpin.png](https://maps.google.com/mapfiles/ms/icons/ylw-pushpin.png)

![blue.png](https://maps.google.com/mapfiles/ms/icons/blue.png)
![green.png](https://maps.google.com/mapfiles/ms/icons/green.png)
![lightblue.png](https://maps.google.com/mapfiles/ms/icons/lightblue.png)
![orange.png](https://maps.google.com/mapfiles/ms/icons/orange.png)
![pink.png](https://maps.google.com/mapfiles/ms/icons/pink.png)
![purple.png](https://maps.google.com/mapfiles/ms/icons/purple.png)
![red.png](https://maps.google.com/mapfiles/ms/icons/red.png)
![yellow.png](https://maps.google.com/mapfiles/ms/icons/yellow.png)

![POI.png](https://maps.google.com/mapfiles/ms/icons/POI.png)
![arts.png](https://maps.google.com/mapfiles/ms/icons/arts.png)
![bar.png](https://maps.google.com/mapfiles/ms/icons/bar.png)
![bus.png](https://maps.google.com/mapfiles/ms/icons/bus.png)
![cabs.png](https://maps.google.com/mapfiles/ms/icons/cabs.png)
![campfire.png](https://maps.google.com/mapfiles/ms/icons/campfire.png)
![campground.png](https://maps.google.com/mapfiles/ms/icons/campground.png)
![caution.png](https://maps.google.com/mapfiles/ms/icons/caution.png)
![coffeehouse.png](https://maps.google.com/mapfiles/ms/icons/coffeehouse.png)
![convienancestore.png](https://maps.google.com/mapfiles/ms/icons/convienancestore.png)
![cycling.png](https://maps.google.com/mapfiles/ms/icons/cycling.png)
![dollar.png](https://maps.google.com/mapfiles/ms/icons/dollar.png)
![drinking_water.png](https://maps.google.com/mapfiles/ms/icons/drinking_water.png)
![earthquake.png](https://maps.google.com/mapfiles/ms/icons/earthquake.png)
![electronics.png](https://maps.google.com/mapfiles/ms/icons/electronics.png)
![ferry.png](https://maps.google.com/mapfiles/ms/icons/ferry.png)
![firedept.png](https://maps.google.com/mapfiles/ms/icons/firedept.png)
![fishing.png](https://maps.google.com/mapfiles/ms/icons/fishing.png)
![flag.png](https://maps.google.com/mapfiles/ms/icons/flag.png)
![gas.png](https://maps.google.com/mapfiles/ms/icons/gas.png)
![golfer.png](https://maps.google.com/mapfiles/ms/icons/golfer.png)
![grocerystore.png](https://maps.google.com/mapfiles/ms/icons/grocerystore.png)
![helicopter.png](https://maps.google.com/mapfiles/ms/icons/helicopter.png)
![hiker.png](https://maps.google.com/mapfiles/ms/icons/hiker.png)
![homegardenbusiness.png](https://maps.google.com/mapfiles/ms/icons/homegardenbusiness.png)
![horsebackriding.png](https://maps.google.com/mapfiles/ms/icons/horsebackriding.png)
![hospitals.png](https://maps.google.com/mapfiles/ms/icons/hospitals.png)
![hotsprings.png](https://maps.google.com/mapfiles/ms/icons/hotsprings.png)
![info.png](https://maps.google.com/mapfiles/ms/icons/info.png)
![landmarks-jp.png](https://maps.google.com/mapfiles/ms/icons/landmarks-jp.png)
![lodging.png](https://maps.google.com/mapfiles/ms/icons/lodging.png)
![marina.png](https://maps.google.com/mapfiles/ms/icons/marina.png)
![mechanic.png](https://maps.google.com/mapfiles/ms/icons/mechanic.png)
![motorcycling.png](https://maps.google.com/mapfiles/ms/icons/motorcycling.png)
![movies.png](https://maps.google.com/mapfiles/ms/icons/movies.png)
![parkinglot.png](https://maps.google.com/mapfiles/ms/icons/parkinglot.png)
![pharmacy-us.png](https://maps.google.com/mapfiles/ms/icons/pharmacy-us.png)
![phone.png](https://maps.google.com/mapfiles/ms/icons/phone.png)
![picnic.png](https://maps.google.com/mapfiles/ms/icons/picnic.png)
![plane.png](https://maps.google.com/mapfiles/ms/icons/plane.png)
![police.png](https://maps.google.com/mapfiles/ms/icons/police.png)
![postoffice-jp.png](https://maps.google.com/mapfiles/ms/icons/postoffice-jp.png)
![postoffice-us.png](https://maps.google.com/mapfiles/ms/icons/postoffice-us.png)
![question.png](https://maps.google.com/mapfiles/ms/icons/question.png)
![rail.png](https://maps.google.com/mapfiles/ms/icons/rail.png)
![rangerstation.png](https://maps.google.com/mapfiles/ms/icons/rangerstation.png)
![realestate.png](https://maps.google.com/mapfiles/ms/icons/realestate.png)
![recycle.png](https://maps.google.com/mapfiles/ms/icons/recycle.png)
![restaurant.png](https://maps.google.com/mapfiles/ms/icons/restaurant.png)
![sailing.png](https://maps.google.com/mapfiles/ms/icons/sailing.png)
![salon.png](https://maps.google.com/mapfiles/ms/icons/salon.png)
![shopping.png](https://maps.google.com/mapfiles/ms/icons/shopping.png)
![snack_bar.png](https://maps.google.com/mapfiles/ms/icons/snack_bar.png)
![snowflake_simple.png](https://maps.google.com/mapfiles/ms/icons/snowflake_simple.png)
![sportvenue.png](https://maps.google.com/mapfiles/ms/icons/sportvenue.png)
![swimming.png](https://maps.google.com/mapfiles/ms/icons/swimming.png)
![toilets.png](https://maps.google.com/mapfiles/ms/icons/toilets.png)
![trail.png](https://maps.google.com/mapfiles/ms/icons/trail.png)
![tree.png](https://maps.google.com/mapfiles/ms/icons/tree.png)
![truck.png](https://maps.google.com/mapfiles/ms/icons/truck.png)
![water.png](https://maps.google.com/mapfiles/ms/icons/water.png)
![waterfalls.png](https://maps.google.com/mapfiles/ms/icons/waterfalls.png)
![webcam.png](https://maps.google.com/mapfiles/ms/icons/webcam.png)
![wheel_chair_accessible.png](https://maps.google.com/mapfiles/ms/icons/wheel_chair_accessible.png)

## `https://maps.google.com/mapfiles/ms/micons/`

![camera.png](https://maps.google.com/mapfiles/ms/micons/camera.png)
![euro.png](https://maps.google.com/mapfiles/ms/micons/euro.png)
![fallingrocks.png](https://maps.google.com/mapfiles/ms/micons/fallingrocks.png)
![info_circle.png](https://maps.google.com/mapfiles/ms/micons/info_circle.png)
![man.png](https://maps.google.com/mapfiles/ms/micons/man.png)
![partly_cloudy.png](https://maps.google.com/mapfiles/ms/micons/partly_cloudy.png)
![rainy.png](https://maps.google.com/mapfiles/ms/micons/rainy.png)
![ski.png](https://maps.google.com/mapfiles/ms/micons/ski.png)
![subway.png](https://maps.google.com/mapfiles/ms/micons/subway.png)
![sunny.png](https://maps.google.com/mapfiles/ms/micons/sunny.png)
![tram.png](https://maps.google.com/mapfiles/ms/micons/tram.png)
![volcano.png](https://maps.google.com/mapfiles/ms/micons/volcano.png)
![woman.png](https://maps.google.com/mapfiles/ms/micons/woman.png)
![yen.png](https://maps.google.com/mapfiles/ms/micons/yen.png)

## [Google Earth/Maps Icons](http://kml4earth.appspot.com/icons.html#kml-icons) `https://maps.google.com/mapfiles/kml/shapes/`

![](https://maps.google.com/mapfiles/kml/shapes/placemark_circle.png)
![](https://maps.google.com/mapfiles/kml/shapes/placemark_circle_highlight.png)
![](https://maps.google.com/mapfiles/kml/shapes/placemark_square.png)
![](https://maps.google.com/mapfiles/kml/shapes/placemark_square_highlight.png)
![](https://maps.google.com/mapfiles/kml/shapes/capital_big.png)
![](https://maps.google.com/mapfiles/kml/shapes/capital_big_highlight.png)
![](https://maps.google.com/mapfiles/kml/shapes/capital_small.png)
![](https://maps.google.com/mapfiles/kml/shapes/capital_small_highlight.png)
![](https://maps.google.com/mapfiles/kml/shapes/broken_link.png)
![](https://maps.google.com/mapfiles/kml/shapes/cross-hairs.png)
![](https://maps.google.com/mapfiles/kml/shapes/cross-hairs_highlight.png)
![](https://maps.google.com/mapfiles/kml/shapes/highway.png)
![](https://maps.google.com/mapfiles/kml/shapes/road_shield1.png)
![](https://maps.google.com/mapfiles/kml/shapes/road_shield2.png)
![](https://maps.google.com/mapfiles/kml/shapes/road_shield3.png)
![](https://maps.google.com/mapfiles/kml/shapes/ruler.png)
![](https://maps.google.com/mapfiles/kml/shapes/terrain.png)

![](https://maps.google.com/mapfiles/kml/shapes/arrow-reverse.png)
![](https://maps.google.com/mapfiles/kml/shapes/arrow.png)
![](https://maps.google.com/mapfiles/kml/shapes/donut.png)
![](https://maps.google.com/mapfiles/kml/shapes/forbidden.png)
![](https://maps.google.com/mapfiles/kml/shapes/open-diamond.png)
![](https://maps.google.com/mapfiles/kml/shapes/polygon.png)
![](https://maps.google.com/mapfiles/kml/shapes/square.png)
![](https://maps.google.com/mapfiles/kml/shapes/star.png)
![](https://maps.google.com/mapfiles/kml/shapes/target.png)
![](https://maps.google.com/mapfiles/kml/shapes/triangle.png)
![](https://maps.google.com/mapfiles/kml/shapes/shaded_dot.png)
![](https://maps.google.com/mapfiles/kml/shapes/church.png)
![](https://maps.google.com/mapfiles/kml/shapes/earthquake.png)
![](https://maps.google.com/mapfiles/kml/shapes/hospitals.png)
![](https://maps.google.com/mapfiles/kml/shapes/mountains.png)
![](https://maps.google.com/mapfiles/kml/shapes/schools.png)
![](https://maps.google.com/mapfiles/kml/shapes/thunderstorm.png)

## [Google Charts Dynamic Icons](https://developers.google.com/chart/image/docs/gallery/dynamic_icons#pins) `https://chart.googleapis.com/chart`

![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=academy|14|000|academy|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=activities|14|000|activities|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=airport|14|000|airport|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=amusement|14|000|amusement|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=aquarium|14|000|aquarium|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=art-gallery|14|000|art-gallery|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=atm|14|000|atm|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=baby|14|000|baby|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=bank-dollar|14|000|bank-dollar|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=bank-euro|14|000|bank-euro|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=bank-intl|14|000|bank-intl|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=bank-pound|14|000|bank-pound|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=bank-yen|14|000|bank-yen|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=bar|14|000|bar|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=barber|14|000|barber|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=beach|14|000|beach|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=beer|14|000|beer|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=bicycle|14|000|bicycle|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=books|14|000|books|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=bowling|14|000|bowling|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=bus|14|000|bus|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=cafe|14|000|cafe|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=camping|14|000|camping|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=car-dealer|14|000|car-dealer|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=car-rental|14|000|car-rental|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=car-repair|14|000|car-repair|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=casino|14|000|casino|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=caution|14|000|caution|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=cemetery-grave|14|000|cemetery-grave|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=cemetery-tomb|14|000|cemetery-tomb|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=cinema|14|000|cinema|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=civic-building|14|000|civic-building|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=computer|14|000|computer|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=corporate|14|000|corporate|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=courthouse|14|000|courthouse|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=fire|14|000|fire|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=flag|14|000|flag|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=floral|14|000|floral|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=helicopter|14|000|helicopter|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=home|14|000|home|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=info|14|000|info|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=landslide|14|000|landslide|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=legal|14|000|legal|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=location|14|000|location|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=locomotive|14|000|locomotive|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=medical|14|000|medical|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=mobile|14|000|mobile|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=motorcycle|14|000|motorcycle|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=music|14|000|music|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=parking|14|000|parking|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=pet|14|000|pet|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=petrol|14|000|petrol|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=phone|14|000|phone|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=picnic|14|000|picnic|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=postal|14|000|postal|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=repair|14|000|repair|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=restaurant|14|000|restaurant|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=sail|14|000|sail|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=school|14|000|school|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=scissors|14|000|scissors|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=ship|14|000|ship|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=shoppingbag|14|000|shoppingbag|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=shoppingcart|14|000|shoppingcart|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=ski|14|000|ski|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=snack|14|000|snack|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=snow|14|000|snow|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=sport|14|000|sport|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=star|14|000|star|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=swim|14|000|swim|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=taxi|14|000|taxi|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=train|14|000|train|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=truck|14|000|truck|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=wc-female|14|000|wc-female|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=wc-male|14|000|wc-male|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=wc|14|000|wc|24|000|FFF)
![](https://chart.googleapis.com/chart?chst=d_simple_text_icon_left&amp;chld=wheelchair|14|000|wheelchair|24|000|FFF)

## [Icons Archive](https://icons.iconarchive.com) `https://icons.iconarchive.com/icons/icons-land/vista-map-markers/`

![](https://icons.iconarchive.com/icons/icons-land/vista-map-markers/48/Map-Marker-Ball-Azure-icon.png)
![](https://icons.iconarchive.com/icons/icons-land/vista-map-markers/48/Map-Marker-Push-Pin-1-Right-Chartreuse-icon.png)
![](https://icons.iconarchive.com/icons/icons-land/vista-map-markers/48/Map-Marker-Bubble-Pink-icon.png)
![](https://icons.iconarchive.com/icons/icons-land/vista-map-markers/48/Map-Marker-Flag-3-Left-Azure-icon.png)
![](https://icons.iconarchive.com/icons/icons-land/vista-map-markers/48/Map-Marker-Marker-Outside-Chartreuse-icon.png)

## Resources

* [Google Map Marker Icon Sprite Generator](http://mapsprites.zineer.com/)