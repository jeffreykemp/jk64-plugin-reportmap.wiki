## Geocode Search

In this example, we have a Country list (which is used to set the **Country** attribute), a Search field (which is set on the **Geocode Item** attribute) and an Address item (which is set on the **Address Item** attribute).

![](https://raw.githubusercontent.com/jeffreykemp/jk64-plugin-reportmap/master/images/plugin-reportmap-search.png)

If the user enters an address or location in the Search field, the map will pan to and zoom to the selected location. If Country was set, the search will be limited to that country (Note: the Country field refreshes the page on change). If the user clicks on the map, the (closest) address will be copied into the Address field.