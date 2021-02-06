If you call jQuery from a href tag (e.g. if you set a link's target attribute to anything like `javascript:$("#map_mymap").reportmap("click",#ID#)`) in some browsers clicking the link will open a new web page showing `[object Object]`.

This is a known issue with embedding calls to jQuery from a href tag and is not specific to this plugin. Ref: https://stackoverflow.com/questions/20845695/jquery-ie-gives-object-object-error-when-displaying-dialogs

The workaround is to wrap the javascript call in a function and call that from your link; e.g. in your page's **Function and Global Variable Declaration** add a function like this:

````
function click_mymap(id) {
    $("#map_mymap").reportmap("click",id);
}
````

Then change your report link to refer to the function, e.g.

````
javascript:click_mymap(#ID#)
````