Use these links in your projects to always get the latest version of p5play:

```
https://p5play.org/v3/planck.min.js
https://p5play.org/v3/p5play.js
```


v3.13 
v3.12 Sep 8, 2023
v3.11 Aug 20, 2023
v3.10 Jul 29, 2023
v3.9 Jul 22, 2023
v3.8 Apr 8, 2023
v3.7 Mar 3, 2023
v3.6 Feb 15, 2023
v3.5 Jan 5, 2023 
v3.4 Dec 18, 2022
v3.3 Dec 7, 2022
v3.2
v3.1 Apr 18, 2022
v2.2 May 4, 2022


### 3.12.5

The dimensions of a sprite that's created from a group with defined dimensions can now be overridden in the sprite's constructor, as users would expect.

```js
let g = new Group();
g.d = 20;

// inherits diameter of 20
new g.Sprite(60, 60);

// overrides with diameter of 40
new g.Sprite(10, 10, 40);
```

### 3.12.4

planck.js bug 263 was fixed, p5play now uses v1 beta16

### 3.12.3

Workaround fix for an error found in v1 beta15 of planck. https://github.com/piqnt/planck.js/issues/263

### 3.12.0

The `offsetA` and `offsetB` properties of `DistanceJoint` and `HingeJoint` were not properly implemented.  @ Raj noticed that changing the offsets would change the positions of the attached sprites, which is not desirable! Also, sprite rotation is now accounted for when drawing joints with offset attachment points. I had previously announced that joints were finalized but the problem was that I tested joints with sprites that were too small for me to see the problems with changing the joint's offsets. Now they are good!

Added `mouse.visible`, a boolean property for easily hiding the mouse, and `mouse.cursor` which can be used to change the mouse's style. Will make a documentation page demoing this.

`kb` letter key properties are now available in upper case, in addition to lower case. When using functions like `kb.pressing()` the key name can be case insensitive, but special keys now uses `camelCase` property names instead of `PascalCase`.

### 3.11.8

Keyboard letter input will not be case sensitive.

See the updated learn page:
https://p5play.org/learn/input_devices.html?page=1

### 3.11.5

Fixed `kb` input detection for letter keys when users are pressing shift.

For other keys like "enter" and "arrowUp", `kb` properties now use camelCase instead of PascalCase which is typical for JS properties, though the input functions, like `kb.pressing` are still not case sensitive for these keys.  I also added a few aliases such as "option" for "alt", "command" and "windows" for "meta", "ctrl" for "control", etc.

Also updated planck to v1.0 beta15

### 3.11.3

Fixed `pixelPerfect` and upgraded planck.js to v1 beta 13.

### 3.11.2

Fixed param check for `applyForce` and `applyForceScaled`.

Also fixed `renderStats` sprite count when sprites are drawn manually in the p5.js draw loop.

### 3.11.1

Upgraded planck.js to v1.0 beta10 which features huge performance improvements! Huge thanks to the lead developer of planck, Ali Shakiba!

### 3.11.0

Check out the updated page on "Advanced Movement"!

https://p5play.org/learn/sprite.html?page=15

This release included a breaking change to the `applyForce` function, as recommended by @ Raj Raizada. It no longer scales the applied force to the sprite's mass. I also created the `bearing` property and `attractTo` function.

### 3.10.12

Made `renderStats` render above all other content drawn on the canvas no matter where it's placed in the p5.js `draw` function, just cause that's how everyone would want to use it and then they don't have to fuss with manually drawing sprites before `renderStats`.

Google Analytics will only load its script once per page now, no matter how many instances of p5play are on a page.

### 3.10.11

Added Google Analytics tracking so I can see how the library is being used. 🕵️‍♂️

Updated the EULA: "You consent to p5play using Google Analytics to track how the p5play library is used."

Also the `Tiles` constructor will now ignore an initial new line character in its first parameter input string. This is so users can use backticks like this:

```js
new Tiles(`
ggg
sssgg
sssssgg
`, 100, 100);
```

Instead of having to use it like this for the tile sprites to appear at the specified position.

```js
new Tiles(`ggg
sssgg
sssssgg
`, 100, 100);
```

### 3.10.10

Changing `camera.zoom` recalculates the camera's visible boundaries, as it should.

### 3.10.9

Fixed issue with sprites not being visible if their collider was set to none and they had overlap sensors.

### 3.10.8

The default `camera` position (centered) is now set when the canvas is created, instead of in frame 1 of pre draw. This is a better way and also enables p5play to be compatible with p5.SceneManager. 

### 3.10.6

Fixed problem with `canvas.resize` not working with p5.js

### 3.10.5

Implemented `resizeCanvas` and `canvas.resize`
https://p5play.org/learn/canvas.html?page=2

### 3.10.1

Fixed bug (regression) that caused inter-group collisions/overlaps to trigger their callback function twice.

### 3.10.0

I've made some important bug fixes in v3.9 so I thought it'd be good to do another minor version bump to v3.10. 🎆 

Also in this update, I took out a lot of deprecated functions I had added warnings to months ago. I removed the `Netcode` class as well, since it will only be useful for multiplayer games in the future and doesn't need to be part of the base p5play.js file. It will be included in p5play-pro.js as part of my upcoming release of p5play Pro features. p5play.min.js is now only 86kb.

Additionally, I fixed a critical bug 🐛  that was found by discord user rajraizada ! Big thanks to him! 

If you always set a sprite's dimensions using the `Sprite` constructor or using group inheritance, you don't have to worry about the ramifications of this bug fix. This bug fix had no negative affects on any p5play.org examples.

TLDR: The default mass of a sprite is now the same whether its dimensions are set in the `Sprite` constructor or defined after the sprite gets created. Check out the updated ["Physical Attributes"](https://p5play.org/learn/sprite.html?page=9) Learn page for a concise explanation of `sprite.mass`.

Here's an in-depth explanation of what the problem was.

In p5play v3 all `Sprite` constructor parameters are optional. This flexibility primarily exists to make p5play easier to learn for beginners, since after learning how to use the constructor most people would prefer using it to create sprites faster. But my intention was to make setting the sprite's position and dimensions later equivalent to setting them in the constructor. I've always promised that in the documentation.

However, Raj noticed that when setting a sprite's width and height after it was created without dimension parameters, the sprite's mass didn't change from the default 50x50 box collider sprite mass. That was not good, a big oversight!

Yet, when a sprite's dimensions change after they've already been defined by the user, the mass of the sprite should not change. This is because p5play doesn't make the assumption that any additional matter is theoretically being added to the sprite as its dimension changes.  That's because in the real world, stretching or squishing an object doesn't change its mass.

```js
function setup() {
	new Canvas(400, 400);

	spriteA = new Sprite();
	log(spriteA.mass); // logs the default sprite's 50x50 box collider mass of ~3.461
	spriteA.w = 20;
	spriteA.h = 100;
	log(spriteA.mass); // mass changes when the sprite's size is initially defined
	
	spriteA.h = 200;
	log(spriteA.mass); // mass doesn't change because the size of the sprite was already set

	spriteB = new Sprite(100, 200, 20, 100);
	log(spriteB.mass); // nearly the same as spriteA
	
	spriteB.h = 200;
	log(spriteB.mass); // mass doesn't change because the size of the sprite was already set
}

function draw() {
	background(255);
}
```

### 3.9.4

Skip drawing sensors unless `sprite.debug` is true.

### 3.9.3

Finalized implementing `RopeJoint`! Will make a Learn page for it soon.

Changing a sprite's collider type will remove all the joints attached to that collider. A console warning appears if users try to change the collider of a sprite that has joints. The sprite's collider type should be set before any joints are added to it or removing joints should be done explicitly with `sprite.joints.removeAll()`

### 3.9.2

Fixed issue with sprites with none colliders having `rotation` set to `NaN`

### 3.9.0

Finalized the implementation of [GlueJoint](https://p5play.org/learn/joints.html?page=0), [DistanceJoint](https://p5play.org/learn/joints.html?page=1), [WheelJoint](https://p5play.org/learn/joints.html?page=2), [HingeJoint](https://p5play.org/learn/joints.html?page=3), and [SliderJoint](https://p5play.org/learn/joints.html?page=4)!

### 3.8.46

p5play's `new Canvas` no longer applies styles to all canvases, just in the `.p5Canvas` class. Also pixelated preset styling is now only applied to a canvas using its individual id.

### 3.8.45

Fix for a regression introduced by v3.8.37 two weeks ago. The algorithm in the `Sprite` constructor can now accurately search for animations if a sprite inherits from multiple groups that have animations with the same names. I forgot how important the order of the `sprite.groups` array is because the function that finds animations needs to start with the lowest subgroup that the sprite is part of and then end with searching for the animation in the `allSprites` group.

### 3.8.44

Quick fix for #249 but I will implement a better fix that'll be available in v3.9

### 3.8.43

I realized the spriteArt page didn't have a color table or any kind of illustration of the default color palette. Whoops!

I decided to update the default color palette in p5play so it now has a color for each letter of the alphabet! (even the letters that don't really have a color commonly associated with them) Then I improved the Learn reference page for the spriteArt function by adding a sketch that illustrates what color each letter represents.

The custom color palette section is now last and I give a brief intro level explanation of what a JavaScript Object is.

https://p5play.org/learn/sprite.html?page=3

### 3.8.39

Actually fixed `joint.springiness` lol

### 3.8.38

The `contro.released` function now properly detects when game controller buttons are released. Thanks to Discord user @Tezumie for reporting that issue.

### 3.8.37

When sprites are added to a group using `group.push` or its alias `group.add`, the sprite will now inherit the group's collision and overlap relationships with other sprites and groups. New group sprites will also inherit any previously set relations as well. Thanks to Discord user @Day for reporting that issue.

Several issues with [q5.js](https://github.com/quinton-ashley/q5.js) compatibility were also fixed recently.

### 3.8.36

Sensors are now sorted to be in the back of the sprite's fixture list when added. This ensures that physics attribute getters only get values from the sprite's most recently added collider, unless it had its colliders removed.

### 3.8.35

Fixed a pretty major oversight in regards to the contact system, which was demonstrated to me by Discord user @Day. In previous versions, for example `colliding` checks would not return a truthy frame value on the first frame of collision, when `collides` returns true. Also when sprites collide and stop colliding on the same exact frame, usually due to colliding with other sprites on that frame, `collides` wouldn't return true like it should. Now it all works just like the input system (ex. presses, pressing, pressed), as described in the docs!

### 3.8.33

Fixed a bug with group collisions not calling their callbacks if it also had contacts with another group, such as allSprites.

### 3.8.32

Bug fixes and fixes for my previous bug fixes... whoops! v3.9 is coming soon.

### 3.8.25

RevoluteJoint was renamed to `HingeJoint`. Added `SliderJoint` (wrapper for PrismaticJoint). Renamed maxTorque and torque to `maxPower` and `power`.

### 3.8.23

GlueJoint, DistanceJoint, WheelJoint, and RevoluteJoint classes have been added to p5play! The implementation of these joints and an additional joint will be finalized in v3.9.

### 3.8.21

Implemented proper mouse dragging detection. Also if a sprite is above multiple sprites that are overlapping, the mouse is only considered to be hovering over the sprite on the highest layer.

### 3.8.18

Fixed `sprite.moveTowards` not reseting velocity to zero if the sprite is so close to the target position that it shouldn't move.

### 3.8.13

Move and rotate functions no longer throw an error if given null arguments, the sprite simply won't move. Enabling this usage will give users more flexibility. I think it'll be especially beneficial for testing multiplayer games in the future.

I've added a new global variable, `netcode`, which is an instance of the p5play `Netcode` class. It contains utility functions like `spriteToBinary` and `binaryToSprite` that will enable online multiplayer. I am not finished with it yet, but I'm publishing the code in case anyone has feedback or wants to collaborate with me on it!

### 3.8.9

Fixed `move` and `moveTo` not working properly if `tileSize` was not 1.

### 3.8.8

The `move`, `moveTo`, `rotate`, and `rotateTo` sprite functions all return a Promise that resolves to true when the movement is finished.

But, if the sprite's movement is interrupted by a new movement or a collision that significantly changes the sprite's trajectory, the promise will resolve to false.

I also fixed a bug that caused `sprite.offset` to not be maintained when changing the sprite's collider type.

### 3.8.5

Added `cavas.w`/`canvas.width` and `canvas.h`/`canvas.height` which you should use instead of the p5.js instance `width` and `height` variables, which are not specific enough and can lead to confusion. I changed all the p5play docs to use `canvas.w` and `canvas.h`.

### 3.8.3

Replaced `sprite.offsetCenter` with a `sprite.offset` object that has x and y properties. It can be changed for a whole group of sprites using `group.offset`. Added support for other group object props like mirror and scale.

### 3.8.0

I added a `offsetCenter` function that enables users to offset the center of a sprite. Also the `rotateTo` and `rotateTowards` functions can now use angles, as suggested by @ busch! I updated the examples:
https://p5play.org/learn/sprite.html?page=7

These functions can still accept position objects with x and y coordinates. However, if you want to provide position coordinates as numbers, then speed must be specified in the function as well.

### 3.7.13

Sensors can be added to a sprite with a collider type of "none". I also added a new function `addSensor` which adds overlap sensors to a sprite. I added `removeColliders` and `removeSensors` but these functions completely remove colliders/sensors so in most cases it's better to use collision functions like `collides` to disable, without entirely removing, overlap sensors, and vice versa, use overlap functions like `overlaps` to disable colliders.

### 3.7.11

Bug fix for group collisions and overlaps. Sprites could not begin contact with a group on the same frame as ending contact with another sprite in the same group.

### 3.7.10

User's can now set the camera's position in the p5.js setup function.

### 3.7.8

In previous versions there was no way to disable an overlap between sprites/groups, without changing the sprite's collider type. A student of @Bobby S. suggested that overlaps could be disabled by explicitly checking for a collision and vice versa. Now why hadn't I thought of that!? 🧠 🧐 

Check out the new "ghost ability" example! 👻 
https://p5play.org/learn/sprite.html?page=6

### 3.7.7

I added a new "made with p5play" intro loading screen, similar to Unity's. But don't worry, it won't show up when you're developing with p5play in VSCode or any popular online code editor. I wanted to keep the loading screen simple but at least making it more interesting and professional looking than p5.js' basic "...loading" text.

What better way to unveil this new feature than with two of my favorite projects that were made with p5play: @Axiom's "Squirrel" art and @Nitmay's "Red Remover" game!

https://quinton-ashley.github.io/Squirrel/Code/index.html
https://thegamebox.ca/redremover.html

![](https://p5play.org/v3/made_with_p5play.png)

### 3.7.6

I added a new sprite property called pixelPerfect for displaying sprites at integer coordinates, while retaining the precise position of the sprite's collider. Useful for pixel art games! 👾

### 3.7.3

Bug fix. Adding an image/animation to a sprite that has no specified dimensions should change it's dimensions.

### 3.7.2

Bug fix for when a sprite's dimensions are not defined in the constructor, then the user would expect the mass to change after they define the sprite's dimensions.

### 3.7.0

Performance improvements!

Collision and overlap handling in p5play (not talking about the physics solver here) is now faster. Behind the scenes of functions like `overlaps` I was using JS Map. Each sprite and group had a map, and these maps used, as keys, the sprites/groups that the sprite/group overlapped with. But, I found out that getting and setting object properties that use integers as keys is nearly twice as fast! So now each sprite and group have unique ids for use in these objects.

Also now when a sprite gets removed that was previously colliding or overlapping with another sprite, it will still trigger  `collided` and `overlapped` callbacks if it has any.

### 3.6.9

Fixed culling bug and the last p5play compatibility issue with q5.js! (at least as far as I've tested)

### 3.6.8

Major bug fixes for testing group collisions. Also group.push (and its alias group.add) can now accept multiple sprites and returns the new length of the group just like Array.push does. Thanks to @calebfoss for reporting these problems!

### 3.6.7

Fixed `rotateTo` bug that caused sprites to spin infinitely. q5.js is now used on every page of p5play.org!

### 3.6.6

Fixed bug with sprite.scale not working. I'll add tests for this so it doesn't happen again.

### 3.6.5

Bug fixes. When a sprite's collider is switched to 'none' it now retains its current position and vector, as expected.

### 3.6.4

I updated the sprite movement page to include the new `angleTo` function. Inspired by @ Andy Shaw#1876's issue report of performance problems with using `moveTo` every frame.
https://p5play.org/learn/sprite.html?page=2

Also `sprite.anis` and `group.anis` objects now function like groups do for sprites, they can enact soft and dynamic inheritance on the animations they contain. Example reference page coming soon!

`sprite.debug = true` now shows the outline of the sprite's collider over the sprite's image/animation. Suggested by @ Lil Bobbity Scribbler#3858 !

### 3.6.3

Added the ability to define a scale for a canvas with the "pixelated" preset.

```js
new Canvas(256, 240, 'pixelated x2');
```

Also entering keyboard input functions now autocorrect number keys inputted as JS Numbers by converting them to a string.

```js
kb.pressing(5)
```

### 3.6.1

Added the version number to the top of the file.

### 3.6.0

@everyone v3.6 includes some critical bug fixes for p5play when used in p5.js instance mode, that were introduced in recent versions of v3.5. I also added beta support for q5.js, a small and fast alternative to p5.js. https://github.com/quinton-ashley/q5.js

In addition, I've made some important changes, to features that were mostly undocumented, which give users a greater degree of control over the drawing, physics stepping, and updating of sprites. :arrows_clockwise: 

Before, if any sprite was drawn manually in the p5.js draw loop with `sprite.draw()`, then every other sprite will not automatically be drawn and must also be drawn manually. That's probably not what most people would expect. Also there was no way to update animations without also progressing time in the physics world. :globe_with_meridians: 

To see how I fixed these problems, check out this new page in the advanced topics section:
https://p5play.org/learn/advanced.html?page=3

I also made some structural/naming improvements to help users known what functions rely on the physics world and which ones do not.

`getSpriteAt` is now `world.getSpriteAt`
`getSpritesAt` is now `world.getSpritesAt`
`updateSprites` is now `world.step` and `allSprites.update`
`p5play.autoDrawSprites` is now  a property of groups and sprites called `autoDraw`
`p5play.autoUpdateSprites` is now  a property of groups and sprites called `autoUpdate`
`world.autoResetAnimation` is now a property of groups and sprites called `resetAnimationsOnChange`
`world.palettes` is now `p5play.palettes`

### 3.5.26 

Fixed #237 and the Turtle class not being able to make a Sprite

### 3.5.23

"p5.play" is now called "p5play"!

### 3.5.20

Fixed a bug that prevented users being unable to set `sprite.ani` to a SpriteAnimation object. For example:

```js
sprite.ani = loadAni('splat00.png', 7);
```

The best way is still to use `sprite.addAni` though:

```js
sprite.addAni('splat00.png', 7);
```

### 3.5.12

Added an experimental function `sprite.addCollider` which adds a collider (fixture) to the sprite's physics body.

It accepts parameters in a similar format to the Sprite constructor except the first two parameters are x and y offsets, the distance the new collider should be from the sprite's (x, y) position.

One limitation of the current implementation is that the collider type can't be changed without losing every collider added to the sprite besides the first. This will be fixed in a future release. 

### 3.5.11

I improved the `contro` interface for getting input from game controllers, adding support for the [GuliKit KingKong 2 Pro Controller](https://www.aliexpress.com/item/1005003624801819.html). I also fixed a vertex mode polygon positioning bug.

### 3.5.10

Setting `sprite.img` or `sprite.image` still changes the image into a single frame animation that the sprite uses. But getting `sprite.img` or `sprite.image` now returns whatever the sprite is displaying, equivalent to `sprite.ani.frameImage`.

### 3.5.9

I noticed some of my students changing the collider of sprites to static and then trying to assign the sprite a new position or size, which isn't how static colliders are intended to be used. 🙈  This caused really crazy errors when other physics bodies interact with a static collider that's had its size changed. But... instead of throwing an error if users try to do this, I just fixed the problem by forcing planck to update a static colliders size when it gets changed! So now the following code is totally fine. 😎 

```js
sprite = new Sprite();
sprite.collider = 'static';
sprite.w = 100;
```

### 3.5.8

Improved user error reports for collide and overlap functions

### 3.5.7

Fixed an bug with setting a circle sprite's collider type after its creation which would cause the sprite to be a box

### 3.5.6

Added `sprite.stroke` and `sprite.strokeWeight`

### 3.5.4

Simplified and added more documentation for getting the state of an input from an input device. <https://p5play.org/learn/input_devices.html>

Also the `inputDevice.pressing` function now returns the amount of frames the user has been pressing the input. Any non-zero number is considered truthy in JS so the function can still be used in `if` statements just like before. This change brings the function inline with user expectations from the other "-ing" functions like `sprite.colliding` and `sprite.overlapping`.

Fixed a bug that prevented `sprite.text = 0` from displaying the text "0" on the sprite.

### 3.5.0

Improved documentation

### 3.4.13

Using the `SpriteAnimation` constructor is now equivalent to using `loadAnimation`. I also fixed inheritance order for animations, if say you had a default animation for the `allSprites` group and a default for the sprite's immediate parent group, then the sprite would inherent the default animation from it's parent group.

### 3.4.7

A sprite with no collider ("none") can now be set to have a "dynamic", "kinematic", or "static" collider.

### 3.4.4

One of my students convinced me that it was a bad decision I made in v3.3.9 (8 days ago) to detach a sprite's scale from the scale of its animations (making it only scale the sprite's collider).

The problem is that if a sprite has a lot of animations, then it's very tedious to go through and scale all of them individually. 😭  I think they're right. If you need to scale a sprite's animation individually you still can, but now it will have a multiplier effect on top of the sprite's scale. I think that makes a lot more sense intuitively. 🧠

Here is the finalized example of using sprite.scale: <https://editor.p5js.org/quinton-ashley/sketches/rQZNY7-n6>

### 3.4.2

Fixed changing the collider type of circle sprite, a regression in 3.4.0 made it turn in to a box. If `moveTo` or `moveTowards` is used with the `mouse` object, the sprite or group will not move until the player performs a mouse input or hovers on the canvas.

### 3.4.1

Fixed origin calculation for non-convex polygon shaped chain colliders. Such as the hourglass in this example:
<https://p5play.org/demos/?file=hourglass.js>

### 3.4.0

I made this page to demonstrate movement sequencing via the power of async/await! 🐢 
<https://p5play.org/learn/sprite.html?page=8>

When working on that page, I noticed a problem with polygon/chain sprite rotations: their (x,y) position changed slightly while the sprite was being rotated! OOF.. 😟 TLDR: I fixed it. 🥳

Turns out planck uses the triangle centroid (vertex averaging) method of determining the center of any polygon physics body, meanwhile I was just taking the total width and height and dividing it in half to get the center. So when rotated, a polygon physics body's center would no longer match up with its center in p5.play. Fast forward a whole day of coding later: problem solved! These changes have no effect on sprites with box, circle, and non-polygon shaped chain sprites. 

### v3.3.10

image/ani related bug fixes

### v3.3.8

Fixed `sprite.scale` which, if used more than once, used to not work how one might expect.

```js
sprite.scale = 2; // scale the sprite 2x its original size
sprite.scale = 2; // expectation: should do nothing
```

In previous versions, if `sprite.scale` was set to 2 more than once it would double the size of the sprite! This is inconsistent behavior, given how the p5.js `scale` function works and how `animation.scale` works. Sprite collider scale values are now always multiples of the original scale the sprite was at, not its current size.

Also HAS SCIENCE GONE TOO FAR?! :man_scientist:  I made it so `sprite.scale` and `sprite.ani.scale` could be used as a number (the average of the x and y scale components) and also as an object with x and y parameters! :test_tube: 

Check out this example: https://editor.p5js.org/quinton-ashley/sketches/rQZNY7-n6

In this update I also added the ability for a sprite's size to be defined by the size of the first image or animation added to it, just like how the Sprite constructor is able to do so if the image/ani is defined in the constructor.

```js
// image/ani in constructor
let ball = new Sprite(ballAnimation);

// image/ani added outside the constructor
let ball = new Sprite();
ball.ani = ballAnimation;
```

### v3.3.5

The v3.3.5 update introduces a preset option called "pixelated" 👾 for the createCanvas function and new Canvas constructor. 
```js
//       (width, height, preset)
new Canvas(256, 240, 'pixelated')
```

Making a retro 8-bit or 16-bit style game with p5.js used to be pretty difficult. That's because by default p5.js runs at high resolutions and low res sketches are displayed at a very small size on modern displays. But now, just by using the "pixelated" preset, p5.js will render chunky pixel goodness! 🕹️ 

How does it work? It scales the canvas to fullscreen while maintaining the aspect ratio of the dimensions given to it. It sets the CSS canvas property "image-rendering" to "pixelated". It also sets the p5.js pixelDensity to 1 and enables noSmooth.

This is the first preset I've made but in the future I will also make a "mobile" preset for mobile touch screen devices that will create on screen buttons that interface with the contro object in p5.play. 📲 

In other news, I've also reverted all the template code links from the jsDelivr CDN back to the p5play.org library location. Students using the CDN links reported problems with p5.play due to their cached library file being outdated. I found out using the CDN links can cache the file on a user's computer for up to seven days! 😲 I'd prefer for users to be able to use the latest features without delay.

### v3.3.4

Fixed the `sprite.scale` setter, if used in p5.js draw and set to the same value it would constantly remove the sprite's collider and add it back at the same scale, now if set to the same scale amount it does nothing, as expected.

### v3.3.3

- The p5.js `keyIsDown` function had already been deprecated in p5.play v3 for a long time. @Caleb Foss (they/them)#6472 pointed out that it's unexpected for p5.play to override this function with the non-equivalent kb.pressing function, which only accepts key names and not key codes. So as of this update any use of the p5.js `keyIsDown` function will result in this error:

```
Error: The p5.js keyIsDown function is outdated and can't be used in p5.play. Trust me, you'll see that the p5.play kb.pressing function is much better. It uses key name strings that are easier to write and easier to read! https://p5play.org/learn/input_devices.html The p5.js keyIsDown function relies on key codes and custom constants for key codes, which are not only hard to remember but were also deprecated in the JavaScript language standards over six years ago and shouldn't be used in new projects. More info: https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/keyCode
```

### v3.3.2

- changing a sprite's collider property with a single letter now works properly in both the Sprite constructor and the collider setter

### v3.3.1

- I fixed a bug caught by @axiom.split . Scaling a sprite's current animation can now be done by setting sprite.ani.scale.x and sprite.ani.scale.y. Each of a sprite's animations can now potentially have their own (x, y) scale.

### v3.3.0

There is one breaking change in this release. The `sprite.move` function's parameter order is now (distance, direction, speed). I promise not to make any more breaking changes like this to existing functions!

I made this change due to feedback from my students. One of my goals with p5.play is to not have many functions that absolutely require more than one parameter. I realized that if I made distance the first parameter in the `move` function then users could set direction and speed separately.

```js
// single parameter usage
sprite.direction = 'up';
sprite.speed = 5;
sprite.move(50);

// multi-param usage
// (distance, direction, speed)
sprite.move(50, 'up', 5);
```

Pretty nice huh? The `rotate` function works similarly.

```js
// single param
sprite.rotationSpeed = 2;
sprite.rotate(90)

// multi-param
// (rotationAmount, speed)
sprite.rotate(90, 2);
```

If no direction is given the sprite will move 'forward', in the direction of it's current angle of rotation, (like in Turtle programming :turtle: ).

```js
turtle.rotate(90)
turtle.move(50)
```

The old `move` function parameter order (direction, speed) can still be used if the direction is a direction name (ex. "up"). The default distance is 1. This is nice for tile based games.

```js
pawn.move('up')
```

This update also improves the `rotate`, `rotateTo`, `rotateTowards` functions. :kirbyRotate: These functions required a lot of complicated math which makes them valuable additions to p5.play. Check out the new learn page: https://p5play.org/learn/sprite.html?page=7

Thanks to @Gabriel Caldas#6327  suggestion, setting the `sprite.img` or `sprite.image` property to a p5.js Image can now add that image to the sprite.  `group.img` and `group.image` work for groups too.

### v3.2.21

- added a reference page for the sprite rotation methods `rotate`, `rotateTo`, `rotateTowards` https://p5play.org/learn/sprite.html?page=7
- fixed the hourglass demo, now it doesn't lose a grain of sand! https://p5play.org/demos/?file=hourglass.js 
- fixed #230 and #231 
- fixed bug in the previous version (v3.2.20) that caused new Sprite not working in the p5.js preload function. `textSize()` doesn't exist until the canvas is created, I didn't know that!

### v3.2.12

Bug fixes!

### v3.2.6

There are now three distinct movement functions: `move` (in a direction, at a fixed speed, across a distance), `moveTo` (to a position, at a fixed speed), and `moveTowards` (towards a position, at a percentage of the distance to that point). Check them out here: https://p5play.org/learn/sprite.html?page=2

### v3.2.2

Any arrow function added to a group will be used as a property setter that will be evaluated when a new sprite from that group is created. https://p5play.org/learn/group.html?page=1 This will work for custom properties now, not just the p5.play sprite properties! To add a function to a Group use the `function` keyword.

Also the `moveTowards` function can now accept any object with (x,y) properties.
```js
enemies = new Group();
enemies.health = () => random(50, 70);
enemies.attack = function () {
  enemies.moveTowards(player);
}
```

### v3.2.1

I added a new mode to the Sprite constructor for making regular polygons!
```js
//        ( x,  y, sideLength, polygonName)
new Sprite(250, 100, 80, 'pentagon');
```
See the updated reference page for more info: <http://p5play.org/learn/sprite.html?page=8>

### v3.2.0

p5.play is now available on Open Processing! Follow me (Quinton Ashley) if you'd like to see what I'll be making with p5.play and I'll follow you back. <https://openprocessing.org/user/350295?o=6&view=sketches>

I've updated how chain and polygon sprites can be created using the Sprite constructor. There are now three different modes: vertex, distance, and line! For more info see the updated reference page: <https://p5play.org/learn/sprite.html?page=7>

I also added auto-correcting to user input functions so case insensitive input strings can be used. In previous versions the following boolean condition would always return false, regardless of if the Enter key or left mouse button was pressed. Now It just works!

```js
(kb.presses('enter') || mouse.presses('LEFT'))
```

### v3.1.5

Fixed a bug in the p5.play `loadImage` function that caused the p5.js internal `preloadCount` (the count of images, JSON, and other data being loaded in the preload function) to go down by two instead of one when using the `addAni` function, which would cause p5.js to run the setup function before other preload content had finished loading.

### v3.1.4

- replaced the sprite and group property `shapeColor` (deprecated) with `color` because it's also used for chains colliders which have lines and not shapes
- changed `colliding` and `overlapping` to return frame counts of how long the collision or overlap has occurred (which are truthy values in JS so they can still be treated like booleans in if statements)
- updated the website to have separate pages for collision and overlap function explanations

<https://p5play.org/learn/sprite.html?page=5>
<https://p5play.org/learn/sprite.html?page=6>

### v3.1.2

CRITICAL fixes for the `collided` and `overlapped` functions which were not working correctly. Also I fixed the input `held` function so that it only returns true if the user releases an input after it was held for 12 frames or longer.

### v3.1.0

This update contains changes to the input system. I'm sorry to make these changes after p5.play v3's release but I think it's important p5.play uses the same verb conjugations for all timing related functions.

I was inspired to make these changes because I'm adding a new paradigm for custom collide and overlap event handling that won't require the use of callback functions and can be used in `if` statements. This feature has been highly requested by my students!

In technical terms, single frame initiative timing functions will use present simple tense naming. Continuous timing functions will use present continuous tense naming. Single frame cessation timing functions will use past simple tense naming. For example `collides`, `colliding`, and `collided`. This will allow users greater control over customizing collision and overlap event response!

`presses` will return true on the first frame the user presses an input. `holds` will return true when the users holds an input for 12 frames (by default). The mouse functions for detecting hovering will be changed to `hovers`, `hovering`, and `hovered`.

Here is an example of the new `collides` function in action. The "old way" will still work too.
```js
// old way
player.collide(block, () => {
  block.remove();
});

// new way
if (player.collides(block)) {
  block.remove()
}
```
`collides` returns true on the first frame a sprite collides with a target sprite, `colliding` returns true while a sprite collides with a target, and `collided` returns true on the frame when contact between the sprite and target ends. `overlaps`, `overlapping`, and `overlapped` functions will be available too.

### v2.3.0 📓

- creating sprites with the Sprite constructor `new Sprite(x, y, w, h)` is equivalent to using `createSprite` so extending Sprite can work properly
- revised the Asteroids example to include winning and losing mechanics
- added a different version of the Asteroids game that [demonstrates how Sprite can be extended][]

### v2.2.8 👾 🪄 💨

- added a new method [Group.cull][] 
- the primary use case for Group.cull is the easy removal of offscreen sprites  
- I also added an [culling example][] to the p5.play site 

### v2.2.6 🌴 

- Quadtree fix when removing sprites #124

### v2.2.5 🚇 🤓 

- tunneling fix with dev logs for demo purposes #214

### v2.2.4 🟢 🔵 🟠 🟡 🔴 ⚪ 

- use createSprite(x, y, r) with three parameters to easily create a placeholder circle
- new feature, you can add animations to groups, sprites can use the animations added to a group it belongs to

### v2.2.3 🎥 

- cameraPop, cameraPush bug fix #218 

### v2.2.2 😮 

Big update to p5.play which now uses ES6 JavaScript classes!

- instanceof works on instances of these classes
- fully backwards compatible with version 1

[Group.cull]: http://127.0.0.1:5501/docs/classes/Group.html#method-cull
[culling example]: https://molleindustria.github.io/p5.play/examples/index.html?fileName=culling.js
[demonstrates how Sprite can be extended]: https://molleindustria.github.io/p5.play/examples/index.html?fileName=extends.js
[callbacks for sprites]: https://molleindustria.github.io/p5.play/docs/classes/Sprite.html#prop-onBounce