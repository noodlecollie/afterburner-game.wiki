There are a number of differences between the Nightfire and Half Life BSP formats that need to be catered for. The `nfbsp-converter.py` script handles the conversion process from a Nightfire BSP to an "Afterburner" BSP, which is in a format better suited for loading into the Half Life engine. This intermediate format is needed because certain features of Nightfire BSPs (eg. 64-character texture strings, node marksurfaces) are not supported by Half Life BSPs.

The conversion is done as a pre-processing step like this, rather than on-demand in the engine, in order to make use of Python's greater flexibility over C, and so that maps do not need to have the conversion process applied on every load.

The conversion process involves the following steps:

## Filter Invalid Leaves

Leaves in Nightfire maps may be empty or solid, and also include information about non-world brush volumes. The non-world leaves can be ignored, as can any solid leaves that have an index greater than 0. Any nodes in the BSP tree that reference these solid leaves should be pointed back to leaf 0, as the Half Life engine expects.

## Filter Invalid Surfaces

Of the leaves that are left, these should be scanned for invalid surfaces. Nightfire maps do, for some reason, include surfaces that do not contain any triangles to draw (perhaps these are for clipping purposes?), and these surfaces would be redundant in the Half Life engine.

## Generate Edges and Surfedges

Nightfire surfaces use triangle indices to specify their polygons. These need to be converted into Half Life's expected format, which is edges. Surfaces then need to have lists of edges (ie. surfedges) built to use when drawing.

## Duplicate Texture Projections

In Nightfire maps, multiple surfaces may reference the same projection axes for their textures or lightmaps. This can cause issues in the Half Life engine because a texture is stored along with its axes in each texinfo. In order for two surfaces to share the same projection axes, they must also share the same texture; this may not necessarily be the case in a Nightfire map. To remedy this, any projection that is referenced from more than one place (be it texture or lightmap axes) should be duplicated.

## Generate Node Marksurfaces

In the Half Life engine, BSP tree nodes must maintain a list of surfaces that lie on their split plane. It used to be the case that these surfaces must be in order in the surfaces lump, but in certain cases in Nightfire maps this ordering constraint would make conversion impossible without modifying or splitting the surfaces themselves. To remedy this, node marksurfaces (ie. lists of surfaces) were added to the Afterburner engine so that nodes can keep lists of arbitrary surfaces in the same way that leaves do.

All that remains to be done in the map conversion is to build these lists for each node. A node's marksurfaces list should contain all planar surfaces from any leaves that are descendants of the node.

## Filter and Compress Visibility Data

Given that leaves have been filtered, the visibility data will need to be updated to reflect the new indices of the leaves. This should just involve ignoring visibility bits that correspond to filtered leaves.

The visibility data should also be compressed, as this is the format the Half Life engine expects.

## Generate Clip Node Trees

A separate tree for solidity calculations does not exist in Nightfire BSPs, so it will need to be built. A static world clip node tree is easy enough to build as it is just a simplified replica of the BSP tree itself, but clip nodes will need to be generated from scratch for submodels. In addition, these trees will need to be "bloated" to correspond to the different hulls that the engine allows.
