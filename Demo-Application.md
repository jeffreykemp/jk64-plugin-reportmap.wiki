Explore many of the features of the plugin in the **[DEMO on apex.oracle.com](https://apex.oracle.com/pls/apex/jk64/r/jk64_report_map)**.

![](https://raw.githubusercontent.com/jeffreykemp/jk64-plugin-reportmap/master/images/demo_app.png)

You can install the demo application in your own APEX workspace, e.g. to examine how the plugin has been used and to make experimental changes.

## PRE-REQUISITES

* **Oracle APEX 18.2** or later
* **Oracle Database 12.1.0.2** or later
* 1000KB available space (approx) (to install supporting objects)

## INSTALLATION

1. Download the [latest release](https://github.com/jeffreykemp/jk64-plugin-reportmap/releases/latest) and unzip it.

2. Import **demo_app.sql** into your workspace.

   a. When prompted, install the supporting objects (optional - although some pages require the supporting objects)

3. Edit the application (**Demo Report Map Plugin**).

   a. Open **Shared Components** / **Component Settings**.

   b. Select **JK64 Report Google Map R1 [Plug-in]**.

   c. Set your **Google API Key**.

> Note: some of the demo pages require certain tables; at this stage the app does not create these tables so you'll have to work these out for yourself. I'm planning to add Supporting Object scripts in a future release.