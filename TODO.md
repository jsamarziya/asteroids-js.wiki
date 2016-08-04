1. Add makefile for subtree management
1. collision detection
 * could do simple circle collision check to get a rough idea if two sprites may be colliding, then if the circles collide, a more exact check
 * these shapes aren't convex polygons, so using SAT would seem to be problematic. However, if we treat the shapes as collections of convext polygons, maybe then we can use SAT?
1. Sprites need z-index property
1. should we disable default event action for every game key?
1. paint background onto separate canvas behind game canvas?
 * separate canvases for each z-index?
1. add debug flag to disable metrics/fps/etc when not needed
1. scoring, extra ships, high score, initials
 * (local storage?) 
1. off-screen canvas optimization?
1. add ship speed to bullet speed when creating bullet?
1. npm (or some other packaging tool)?
1. constants class?
 * not sure it works out. many constants are really meant to be private to a given class (if only we could do that). also, some constants are generic game constants, and some are specific to asteroids.
1. mrdoob stats? https://github.com/mrdoob/stats.js/
1. need a friction function (ship velocity damping) (?)
 * if you do this, you have to base it on the directional velocity - you can't evaluate dx and dy separately
1. debugging
 * keypress state
1. audio
 * http://www.freesound.org/
 * thrust 
1. improve asteroid shape algorithm
 * the protrusions could be a little less pronounced on some of the shapes
 * notches (v) are okay, but points (^) are not
 * can we make angled notches like in the original game?
1. twinkle star field?
 * could also make stars various colors (or shades of grey)
1. <s>modules?</s>
 * *AFAICT, modules are not yet supported in browsers.*
1. <s>translate origin to center of canvas (and mirror on the Y-axis)
i.e. `ctx.translate(canvas.width / 2, canvas.height / 2); ctx.scale(1, -1);`</s>
 * *I tried this but I'm not sure I like this better than the default coordinate system.*
