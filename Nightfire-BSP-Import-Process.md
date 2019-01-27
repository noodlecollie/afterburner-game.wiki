These page was previously used to document the loading of Nightfire BSPs into the engine. However, we have hit a roadblock with this process: sub-models in Half-Life BSPs (eg. brush entities like doors) are partially integrated into the map's main BSP tree, whereas Nightfire sub-models are not. This makes it impossible to load Nightfire BSPs without making significant changes to the BSP structure.

The technical reason for this is that the engine expects the surfaces used by the sub-model to be present somewhere in the main BSP tree. It uses this sub-tree as the primary hull (hull 0) when performing collision detection with the sub-model, and expects hulls 0-3 to be defined additionally with clip nodes.

The original plan for converting a Nightfire BSP was to generate clip node trees manually and point sub-models to these trees. However, the engine uses the clip node index for hull 0 as an index into the main BSP tree; since the clip nodes are generated in addition to the main BSP tree, the index of the first clip node is out of range of the BSP tree nodes and causes an engine crash.

Some possible ways forward are as follows. Note that methods 1 and 2 would not eliminate any of the other potential issues we have with building clip nodes manually (ie. ensuring that the collision trees are actually accurate, which is proving difficult at the moment).

### 1.
Using the current `nfbsp-converter` script to build the BSP tree sections that would be required for the Nightfire sub-models. These can technically be added onto the end of the existing node and leaf arrays; in this case, indexing into the BSP nodes by the engine would still work as the index would no longer be out of range. However, this approach would require the BSP algorithm to be run on the surfaces of each sub-model, which may split them. Splitting a surface would require re-generation of all the original surface's data from scratch, including edges, texture projections and lighting. This would be a lot of work and would be essentially replicating functionality that the existing map compile tools perform much better.

### 2.
Modify the existing code to break the dependency of sub-models on the BSP tree. This would require creating a property on the engine model to specify that the hull 0 head node index should not be used to index into the main BSP tree. As a result, the functions that rely on this behaviour would need to have counterparts written for these cases. The affected functions are:

* `R_DecalShoot()` - calls through to `R_DecalNode()` and passes the BSP node to search from. This function searches the BSP tree for the plane on which the gunshot occurred, and tests against each surface on that plane. If the decal is within the surface edges, it is created.
* `R_LightForPoint()` - calls through to `R_RecursiveLightPoint()` and passes the BSP node to search from. Given a point passed in, this function recursively checks against BSP nodes to find planes that contain the point. The lightmap values of the surfaces on the plane that contain the point are returned via global variables.
* `R_DrawBrushModel()` - calls through to `R_MarkLights()` and passes the BSP node to search from. This function checks which node planes are within the radius of the specified light and subsequently checks their surfaces. The surfaces that are within range of the light are marked with a dynamic lighting flag.
* `R_DrawStaticModel()` - also calls `R_MarkLights()`.

These functions simply use the BSP tree for surface lookup. They could in theory be modified to iterate over all faces in the model, or to use some other hierarchical method of storing the faces (such as an octree) that wouldn't require applying the BSP algorithm to the sub-models.

### 3.
Ditch the current conversion method and recompile Nightfire BSPs to a Half-Life-compatible format.

While sidestepping all of the issues above, this method would still require some work with regards to textures. Nightfire textures are provided on the file system as PNGs, so the compile tools would have to be modified to write these texture paths into the BSP instead of WAD textures. The texture path in the BSP textures lump, currently limited to 16 characters, would have to be lengthened, and `vrad.exe` would likely have to be updated to read PNG textures in order to calculate the colour of reflected light rays.

## Links

* [[Nightfire BSP format|Nightfire-BSP-Format]]
* [[BSP pre-processing step|BSP-Loading]]