So, you've a beautiful map but now you want to change it. What do?

## Polygons and Points (Regions and anything with a fixed point)

Simplest method would be to edit the map on the live server, using QGIS's handy web connection functions, if your server is properly configured and close enough to your physical location that the latency doesn't drive you insane. Failing that, your best bet is probably going to be straight SQL, after making edits to a local database copy through QGIS. Just make sure to turn on region labels (set it to ID) so you know which region you're touching.

After that, run an SQL UPDATE command against the geodata table for the regions you altered, and an INSERT for the new ones you've added. Just remember to keep track of what you've changed.

## Base Layers (Pretty colors) ##

This is a bit more complex, and while I suspect it *is* doable over a live connection, I'd stick to files. This comes in two parts, adding the layer to the map, and telling the game to give players the option.

### Adding the Layer ###

First, you're going to want to add your new map data layer. If you want a nice graphical map, this will likely be a raster layer, or if you're going pure-GIS you'll be configuring your .qgs project to how you want your specific polygons displayed.

If you're importing a raster layer, well, you can import basically anything for this, so... import you map, make sure you match up some points so QGIS knows what things should match up to what other things and have fun.

### Displaying the Option ###

To add a base layer for users to select, you'll want to edit map.js located at /src/BM2/SiteBundle/Resources/public/map/ and add something like this:

> 	var new_base = new OpenLayers.Layer.WMS(mapstrings.newmap,
> 	   tilecache_url,  {
> 	   layers: 'basic2019',
> 	   format: 'image/png',
> 	   isBaseLayer:  true
> 	});
> 	map.addLayer(new_base);
> 	map.setLayerIndex(new_base, 0);

... and ensure that the mapstrings array var above that has a entry for "newmap".

After that, if you're using a similar tilecache configuration to M&F itself, you'll want to ensure that your tilecache config knows what to pass to the QGIS server layer wise in order to call the specific map that you're looking for. This is likely in the same branch of folders that all your other config files are in for your server.