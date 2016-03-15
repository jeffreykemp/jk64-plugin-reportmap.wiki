## Application-level Attributes

1. **Google API Key**

   Optional. If you don't set this, you may get a "Google Maps API warning: NoApiKeys" warning in the console log. You can add this later if required. Refer: https://developers.google.com/maps/documentation/javascript/get-api-key#get-an-api-key

## Component-level Attributes

1. **Min. Map Height**

   Desired height (in pixels) of the map region. Note: the width will adjust according to the available area of the containing window.

2. **Set Item Name to ID on Click**

   When the user clicks on a map marker, the corresponding ID from your data will be copied to this page item.

3. **Zoom Level on Click**

   When the user clicks on a map marker, or adds a new marker, zoom the map to this level. Set to blank to not zoom on click.

4. **Synchronize with Item**

   Position of the marker will be retrieved from and stored in this item as a Lat,Long value. Also, if the item value is changed, the marker will be moved on the map.

5. **Marker Icon**

   URL to the icon to show for the marker. Leave blank for the default red Google pin.

6. **Initial Map Position**

   Set the latitude and longitude as a pair of numbers to be used to position the map on page load, if no pin coordinates have been provided by the page item.

7. **Circle Radius Item**

   Set to an item which contains the distance (in Kilometres) to draw a circle around the click point. Leave blank to not draw a circle. If the item is changed, the circle will be updated. If you set this attribute, you must also set Synchronize with Item.

8. **Enable Google Sign-In**

   Set to Yes to enable Google sign-in on the map. Only works if you set the Google API Key.

9. **Geocode Item**

   Set to a text item on the page. If the text item contains the name of a location or an address, a Google Maps Geocode search will be done and, if found, the map will be moved to that location and a pin shown. NOTE: requires a Google API key to be set at the application level.

10. **Restrict to Country code**

   Leave blank to allow geocoding to find any place on earth. Set to country code (see https://developers.google.com/public-data/docs/canonical/countries_csv for valid values) to restrict geocoder to that country.