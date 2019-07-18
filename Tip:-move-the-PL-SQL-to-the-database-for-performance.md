By default when you install the plugin, the PL/SQL code for it is loaded into your APEX application. This is convenient but it means it is compiled at runtime whenever the page is refreshed, which may cause a small reduction in performance.

It is recommended to move the PL/SQL to the database. To do this, follow these steps:

1. Get the file `src/jk64reportmap_r1_pkg.sql` from the repository.

2. Edit it to remove the lines with "*****":
    ````
    /**********************************************************    <-- remove this line
    create or replace package jk64reportmap_r1_pkg as
    -- jk64 ReportMap v1.0 Jul 2019

    ...

    end jk64reportmap_r1_pkg;
    /

    create or replace package body jk64reportmap_r1_pkg as
    **********************************************************/    <-- remove this line
    -- jk64 ReportMap v1.0 Jul 2019

    ...

    /**********************************************************    <-- remove this line
    end jk64reportmap_r1_pkg;
    **********************************************************/    <-- remove this line
    ````

3. Compile this package (`jk64reportmap_r1`) on your database.

4. Edit the plugin.

   - Remove the contents of **PL/SQL Code**

   - Change Callbacks - Render Procedure/Function Name to:
     ````
     jk64reportmap_r1_pkg.render
     ````

   - Change Callbacks - AJAX Procedure/Function Name to:
     ````
     jk64reportmap_r1_pkg.ajax
     ````