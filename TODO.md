1. fix Ship.update() (it doesn't use dt like it should)
1. scale is needed in Sprite.update()
 * should we just refer to asteroids.scale? seems hinky, but do we really need more than one instance of the game? OTOH, the sprite classes are less portable/reusable if they make reference to the game singleton.
 * could pass Game instance to each sprite created. (Asteroids extends Game). Game manages all sprites.
1. add ship speed to bullet speed when creating bullet?
1. constants class?
1. wraparound
1. need a friction function (ship velocity damping)
1. inline documentation
1. size canvas according to window size
1. maximize canvas when switching to full screen
 * restore canvas size when exiting full screen
1. debugging
 * keypress state
1. audio
 * thrust 
1. high score, initials
 * (local storage?)
1. improve asteroid shape algorithm
 * the protrusions could be a little less pronounced on some of the shapes
 * notches (v) are okay, but points (^) are not
 * can we make angled notches like in the original game?
1. twinkle star field?
1. <s>modules?</s>
 * *AFAICT, modules are not yet supported in browsers.*
1. <s>translate origin to center of canvas (and mirror on the Y-axis)
i.e. `ctx.translate(canvas.width / 2, canvas.height / 2); ctx.scale(1, -1);`</s>
 * *I tried this but I'm not sure I like this better than the default coordinate system.*
