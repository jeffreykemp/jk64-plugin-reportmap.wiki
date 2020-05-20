Explore many of the features of the plugin in the **[DEMO on apex.oracle.com](https://apex.oracle.com/pls/apex/jk64/r/jk64_report_map)**.

![](https://raw.githubusercontent.com/jeffreykemp/jk64-plugin-reportmap/master/demo_src/images/demo_app.png)

**You can install the demo application in your own APEX workspace**, e.g. to examine how the plugin has been used and to make experimental changes.

> The following is under development - not all instructions apply to the current release.

## PRE-REQUISITES for Demo Application

* **Oracle APEX 18.2** or later
* **Oracle Database 12.1.0.2** or later
* 400KB available space (approx) *(to install supporting objects)*

## INSTALLATION of Demo Application

1. Download the [latest release](https://github.com/jeffreykemp/jk64-plugin-reportmap/releases/latest) and unzip it.

2. Import the demo application into your workspace.

   a. Open the **Application Builder** / **Import**.

   b. Choose the file to import.

      * If you are on Oracle APEX **18.2** to **19.2**: **`demo_app_182.sql`**.
      * If you are on Oracle APEX **20.1** or later: **`demo_app_201.sql`**.

   c. Follow the steps to complete the installation.

      * (OPTIONAL) when prompted, install the supporting objects *(required for some pages to work)*

3. If you installed the supporting objects, they would have been seeded with data EXCEPT for the country border geometry data. If you wish to load the country borders, log into your database and run the following:

   ````
   SQL> @src/jk64demo_countries_geometry.sql
   SQL> COMMIT;
   ````

4. Edit the application (**Demo Report Map Plugin**).

   a. Open **Shared Components** / **Component Settings**.

   b. Select **JK64 Report Google Map R1 [Plug-in]**.

   c. Set your **Google API Key**.

5. Enjoy, Explore, and Experiment!