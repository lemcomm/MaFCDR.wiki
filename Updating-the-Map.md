So, you've a beautiful map but now you want to change it. What do?

Simplest method would be to edit the map on the live server, using QGIS's handy web connection functions, if your server is properly configured and close enough to your physical location that the latency doesn't drive you insane. Failing that, your best bet is probably going to be straight SQL, after making edits to a local database copy through QGIS. Just make sure to turn on region labels (set it to ID) so you know which region you're touching.

After that, run an SQL UPDATE command against the geodata table for the regions you altered, and an INSERT for the new ones you've added. Just remember to keep track of what you've changed.