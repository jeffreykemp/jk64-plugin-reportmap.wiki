If you are using an older version of the plugin and wish to upgrade to the latest version, review the notes below for the version you are upgrading to.

## From any prior version to v1.0 ##

Version 1.0 represents a major rework of the plugin, involving many changes to its attributes and behaviour. For this reason v1.0 has a different internal ID (COM.JK64.REPORT_GOOGLE_MAP_R1) to the v0.x releases so that when you import it, it will be created as a new plugin instead of overwriting the old plugin. After installing v1.0, the two versions of the plugin can safely co-exist while you upgrade each page that uses the plugin.

**Don't be intimidated.** It'll probably be easier than the instructions below make it seem. Also, feel free to [email me](mailto:jeff@jk64.com) with any questions, and I will endeavour to respond within 24 hours with an answer.

1. Take a backup of your application by exporting it, in case you get stuck and need to revert all the changes.
2. Install the plugin (`region_type_plugin_com_jk64_report_google_map.sql`).
3. Set the Component Settings for the plugin (at minimum, the Google Maps API Key).
4. On each page that uses the plugin:
   1. Right-click on the old plugin region and select "Duplicate".
   2. Copy the region, SQL query and plugin attributes from the old plugin to the new one, where possible.
   3. Re-implement features that have changed, such as Set Item ID on Click; for example, some features now require using a dynamic action on the plugin. Review the Plugin Attributes for more information on each attribute that has been changed.
   4. Delete the old plugin region.
   5. Test all features and behaviour related to the map region.

## From version 0.9.1 or earlier to v0.10 ##

Review the [Release Notes for v0.10](https://github.com/jeffreykemp/jk64-plugin-reportmap/releases/tag/v0.10)