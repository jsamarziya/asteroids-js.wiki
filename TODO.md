1. bullets can pass right through small targets
    *  need to consider the space the bullet travels through during dt
    * maybe the bounding region needs to be a line - i.e. the bullet has a "tail". But does the tail length vary with dt? But maybe we can cheat and make the length based on reference dt?
1. fix collision checking for objects that are on borders of playfield (need multiple hit regions and bounding regions?)
1. overlay: find a good font, or draw vector numbers
1. asteroid minimum speed is too slow
    * also, child asteroids should not overlap so much at creation point
1. Check for clear area before creating ship
1. When creating asteroids, do we need to check for clearance to ship, or can we drop a rock right on it?
1. add ship explosion graphics
1. set RPM of each child asteroid so as to conserve angular momentum?
1. UFOs
1. should we disable default event action for every game key?
1. paint background onto separate canvas behind game canvas?
    * separate canvases for each z-index?
    * probably want to get some metrics in place to see if it actually improves performance
1. add debug flag to disable metrics/fps/etc when not needed
1. ~~scoring~~, extra ships, high score, initials
     * (local storage?) 
1. off-screen canvas optimization?
     * probably want to get some metrics in place to see if it actually improves performance
1. <s>add ship speed to bullet speed when creating bullet?</s>
     * doesn't appear to be needed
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
    * https://opengameart.org/
    * <s>thrust</s>/<s>fire</s>/<s>asteroid explosion</s>/<s>ship explosion</s>/new ship/hyperspace/ufo/<s>pause</s>
    * mute
    * volume controls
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
1. Add in-game credits page
