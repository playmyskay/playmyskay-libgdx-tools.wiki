# Common
## Source
[GridCreator.java](https://github.com/playmyskay/playmyskay-libgdx-tools/blob/72a982ed04d420e29a2e552ee98c5358ddac590d/src/main/java/com/playmyskay/debug/GridCreator.java)

## Description
This helper class is able to construct visible grids on all planes (xy, xz, yz) (i.e. for debugging purposes). The grids can be customized by color, size and position. The current implementation returns an object of type ModelInstance which could be rendered by an object of type ModelBatch.

[fullscreen](https://raw.githubusercontent.com/playmyskay/wikistuff/master/DebugGridCreator03.png)
![](https://github.com/playmyskay/wikistuff/blob/master/DebugGridCreator03.png)

[fullscreen](https://raw.githubusercontent.com/playmyskay/wikistuff/master/DebugGridCreator01.png)
![](https://github.com/playmyskay/wikistuff/blob/master/DebugGridCreator01.png)

## Recommendations

Render with depthFunc = GL_FALSE otherwise the grid lines could be conflict with other vertices (i.e. lines). Furthermore you should render the grids before rendering the entire world.

# Usage examples

**Simple usage examples:**

_xy plane:_

`GridCreator.create().gridXY(50f).finish()`


_xz plane:_ 

`GridCreator.create().gridXZ(50f).finish()`


_yz plane:_ 

`GridCreator.create().gridYZ(50f).finish()`


_all planes:_

`GridCreator.create().grid(50f).finish()`


**Changing color and position per grid:**

`GridCreator.create().color(1f, 0f, 0f, 1f).gridYZ(50f).color(0f, 1f, 0f, 1f).pos(0f, 10f, 0f).gridXZ(50f).finish()`

This would lead to a yz grid grid (red colored) and to a xz grid at 10f on y axis (blue colored). 


**Usage example with hard invocation:**

`GridCreator.create().color(0f, 1f, 0f, 1f).gridXY(100f).color(1f, 0, 0, 1f).gridXZ(100f)
				.pos(40f, 0, 0).color(0f, 0f, 1f, 1f).gridYZ(40f).finish();`

