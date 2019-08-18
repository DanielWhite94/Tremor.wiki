# TODOs
## General
* write readme
* update engine makefile to produce static library
	* add demo makefile to use this static library (and sort headers stuff)
	* update root makefile to do both
	* update gitignore files

## Features
* slopes - potentially possible but was hard when tried. idea is to make block height depend on x/y offset into block's cell
* textured walls - transparency - tricky part will be that this requires fully drawing all blocks, no height cutoffs etc like we have currently. although if we know a particular block's texture is fully opaque then can still stop rendering any smaller blocks beyond
* textured floors (ceilings may need more thought for when outside) - these should help make ground look better during jump/crouch. also presumably similar algo applies to drawing textured block tops
* skybox
* objects, with any number of rotation images allowed - some fixed to grid, some not and moveable
* fog, underwater and other effects
	* make fogcolour, then mix with this when drawing, take weighted average based on distance
	* black works as fog colour for night, white can work for day, perhaps blue will work for underwater
* roll effect - can simply rotate image after rendering, or have function to map coordinates while drawing (though may be gaps between diagonal lines this way?)
* portals and mirrors - ray can be redirected when it hits things, can add a 'tint', border and other imperfections to make more clear there is a portal/mirror

## Optimisations
* to speedup rendering, as we reverse back through stack, if we are soon to draw another block over the one we want to draw now, then may only have to draw say two small segments above and below where the next block will be (other cases possible)

## Bugs
* demo prevent walking into walls - need to identify and fix off-by-one ish error first (said error seems to exist within renderBlocks and renderTopDown)
* renderTopDown in minimap mode drawing blocks and highlighting cells can overlap edges of minimap, also bug with horizontal grid lines