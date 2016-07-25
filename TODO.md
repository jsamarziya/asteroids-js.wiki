1. modify sprite rotation to units of RPM
1. improve asteroid shape algorithm - it's a little pointy
1. wraparound
1. need a friction function (ship velocity damping)
1. inline documentation
1. size canvas according to window size
1. maximize canvas when switching to full screen
 * restore canvas size when exiting full screen
1. debugging
 * keypress state
1. canvas
 * align center
 * dark gray border
 * black page background
1. audio
 * thrust 
1. high score, initials
 * (local storage?)
1. <s>modules?</s>
 * AFAICT they're not yet supported in browsers
1. <s>translate origin to center of canvas (and mirror on the Y-axis)
i.e. `ctx.translate(canvas.width / 2, canvas.height / 2); ctx.scale(1, -1);`</s>
 * *I tried this but I'm not sure I like this better than the default coordinate system.*
