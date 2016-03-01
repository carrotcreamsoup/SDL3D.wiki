An object geometry group is a group of [[ObjectGeometries|ObjectGeometry]]. You load these geometries from an _.obj_ file. When creating those, make sure you save them as individual objects in the _.obj_ file.

Object geometry coords found in the _.obj_ file are in [[pixels, not meters|Pixels vs Meters]]. See [[ResouceManager's addObjectGeometryGroup|ResourceManager#addObjectGeometryGroup]] for details on how to add a group from an object file.

# _[[Class|Class vs Module]]_ ObjectGeometryGroup
* _[[Constructor|Understanding the Lua API reference#constructors]]_ [ObjectGeometryGroup](#objectGeometryGroup)
* [getName](#getName)
* [addObjectGeometry](#addObjectGeometry)
* [findObjectGeometry](#findObjectGeometry)
* [getObjectGeometries](#getObjectGeometries)

### <a name="objectGeometryGroup"></a>ObjectGeometryGroup(_string_ name)
Construct an object geometry group from Lua. You can use [[ResourceManager's addCustomObjectGeometryGroup()|ResourceManager#addCustomObjectGeometryGroup]] to track it if you'd like to.

### <a name="getName"></a>_string_ getName()
Get the object geometry group's name.

### <a name="addObjectGeometry"></a>_[[ObjectGeometry]]&_ addObjectGeometry(_[[ObjectGeometry]]&_ objectGeometry)
Add an [[ObjectGeometry]]. This allows you to separate custom-made object geometries into a group. Keep in mind that the name is fetched from the object geometry and it has to be unique in this group.

### <a name="findObjectGeometry"></a>_[[ObjectGeometry]]&_ findObjectGeometry(_String_ objectGeometryName)
Find an [[ObjectGeometry]] within this group.

### <a name="getObjectGeometries"></a>_\{[[ObjectGeometry]]&\}_ getObjectGeometries()
Get all [[ObjectGeometries|ObjectGeometry]] in this group. This is useful for adding all object geometries of a file in the game, for example.