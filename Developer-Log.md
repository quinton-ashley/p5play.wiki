## Dev Log : August 13, 2022 : Why p5.play?

While I was working on p5.play v3 over the past few months I had a lot of time to think about why young students especially would benefit from learning p5.play before learning how to use Unity or Unreal Engine.

First of course, JavaScript is commonly taught in AP CS Principles and similar courses. JS is also a more versatile language than C#.

Secondly, Unity is great for experienced programmers that can type out a bunch of code before testing it. Yet, beginners benefit from being able to easily test each line they write because they don't trust that they're doing the right thing unless they can see it work. I've heard from my students with older computers that having to wait even a few seconds for Unity to compile C# and load their game over and over again really hurts the beginner dev experience. By comparison, the immediacy of p5.play is a huge asset.

Thirdly, students can just focus on the code. Everything in a p5.play sketch has to be created programmatically. Although I do think having a simple level editor for placing sprites and sprite groups would be nice, and I might work on that in the future, it's also nice that in p5.play students don't also have to learn how to use a big editor app like Unity that has tons of advanced features and huge menus.

## Dev Log : August 14, 2022 : The Importance of Documenting p5.play

I've been working on the reference documentation for the p5.play website over the past few days. I created p5-mini to embed p5.js sketches with instance mode previews and even with 22 running on one page the performance is great.

I'm making these reference pages because documentation pages are such a big info dump and not a good way for beginners to learn about code libraries. When I first started teaching CS I constantly made the mistake of giving my students too much information at once. I learned that I have to give kids the minimum amount of information at each step in the learning process so they have space to think of questions and thus be more interested in seeking out answers. Teachers are storytellers in a sense. Giving too much info at once is ruining the story but going too slow/being too pedantic is boring too. I want my reference pages to be an online textbook that people can use to interactively learn about p5.play at their own pace.

One of my motivations for making p5.play v3, apart from the old versions being outdated, is so that I could provide young programmers the kind of extensive documentation that I wanted (but never got) from Apple when I tried to learn how to use their SpriteKit game engine for iOS. Objective-C had become a crusty old language by the beginning of 2014, so that certainly didn't help. But Apple's documentation was so awful that if I was a less ~~stubborn~~ determined person I probably would've quit programming altogether. I did end up realizing that SpriteKit was too slow and debugging was impossible (couldn't have more than a dozen debug sprites on the screen without it crashing or frame crawling) so I quit using it. I was duped by Apple's Developer's Conference videos of SpriteKit and I really should've tried Unity instead (their documentation and tutorials are great). Fortunately I didn't let that experience put me off programming in general though!

So anyways, whether the p5.play reference pages work for people is just as important as important to me as whether the code works. I'm still working on it but if you have any comments on what I have so far please let me know!

## Dev Log : August 14, 2022 : New Logo

![old logo](https://p5play.org/v2/examples/assets/asterisk_normal0001.png)
↗️
<img src="https://p5play.org/logo.svg" width="256" />

The old p5.play logo was very cute and I'm still going to keep the little asterisk guy in the examples but I figured the it didn't really communicate what I'm trying to have p5.play v3 represent. I still want the logo to look fun but not too childish. p5.play has grown up a bit! The new logo communicates with its shape that this version of p5.play has some more advanced features but it is simple too, using only two flat colors.

## Dev Log : August 25, 2022 : What is a Sprite? (more info)

A Sprite in p5.play is a container that can have visual components AND/OR a physics body.

The original p5.play used this design for the Sprite class and so do other modern game engines, even though historically the term "sprite" is more narrowly defined as a bit-map image that could move across a screen with hardware rendering. Kids don't have that preconception though.

As teachers we must always be willing to challenge our preconceptions about how things _should_ work and be open to the possibilities of how things _could_ work. Building on what _was_ to teach what _is_. JavaScript itself and its programming paradigms are not set in stone.

In this Dev Log I'm going to give really in-depth and technical explanations of stuff that I think will be innate for kids learning p5.play. It's a bit like how senior citizens must get a detailed step by step instructions on how to use an iPad but a three year old can unlock the screen and film themselves without even understanding the concept of a passcode... or numbers!

When young students want to create a sprite, the assumption I based p5.play's new design on is that they also want a collider, so creating a sprite adds a box collider to the sprite by default. Not a super radical design choice for a physics based game engine right?

On the first few [Sprite reference pages](https://p5play.org/learn/sprite.html) I actually have the mini-examples not use any inputs in the Sprite constructor. I did that because multi-parameter constructors and functions, even rigid ones with only one set of valid inputs, require the user to memorize how inputs must be ordered or refer to documentation. They're inherently not as readable and beginner friendly as verbosely setting property values.

```js
let sprite = new Sprite();
sprite.width = 40;
sprite.height = 20;
```

p5.play can seamlessly replace the sprite's default box collider with a circle collider if the user sets a diameter for the sprite. This happens "behind the scenes" in the diameter setter.

```js
let sprite = new Sprite();
sprite.diameter = 50;
```

This was not possible before JS property getters and setters were introduced! This is a bit remarkable for us seasoned programmers but it's irrelevant to beginner programmers. They think, "Why wouldn't setting the sprite's diameter make it have a circle collider?". Remember, they have no intellectual baggage regarding what properties, constructors, and methods are. Yet, when I learned how getters and setters could be used in JavaScript I had to replace my old mental model I had from using Java that functions were for doing stuff and properties were for storing stuff.

Another interesting use of getters and setters in p5.play is with the custom draw function. Users can set custom draw functions for sprites like this:

```js
sprite.draw = () => {
  rect(0, 0, 30, 50);
};
```

The draw function can then be used to draw sprites in the p5.js draw loop:

```js
sprite.draw();
```

But wait, `sprite.draw`, is actually a getter/setter and it's not getting and setting the same function! `sprite.draw` sets the user's custom `sprite._draw` function and `sprite.draw` gets the `sprite._display` function, which does some stuff before and after calling the default or user's custom `sprite._draw` function.

```js
// p5.play source

get draw() {
  return this._display;
}

set draw(val) {
  this._draw = val;
}
```

Beginner programmers using p5.play don't need to know or care that this is happening. In previous versions of p5.play custom draw functions for sprite were achieved by having the user actually set the `sprite.draw` property but then use `drawSprite(sprite);` which used the private `sprite.display` function for displaying the sprite, which is a bit cumbersome by comparison.

Another clever use of getters and setters is with the `ani` property. Here's the old paradigm for changing the sprite's animation:

```js
sprite.changeAnimation('jump');
```

And here's the new paradigm:

```js
sprite.ani = 'jump';
```

Isn't that cool?

Anyways, back to the `Sprite` constructor, which can be used to define the collider because p5.play sprites don't need to have a `p5.Image` or `SpriteAnimation`...

```js
let ball = new Sprite(x, y, d);
```

...and also an image or animation can be added to a sprite after it gets created.

```js
let ball = new Sprite(x, y, d);
ball.addImg(img);
```

The `Sprite` constructor can also be used with a loaded image or animation, from which it can derive the width and height of the collider.

```js
let box = new Sprite(img, x, y);
```

...or both the visuals and physics collider of the sprite can be specified in the constructor.

```js
let box = new Sprite(img, x, y, w, h);
let ball = new Sprite(img, x, y, d);
```

The flexibility that the Sprite constructor offers might seem unusual for older programmers that are used to more rigid APIs but I'd argue this flexibility is quite nice for kids learning how to code.

Yet, just because you _can_ fully load the constructor, doesn't mean you _should_...

```js
//                  (img/ani, x, y,  w,  h, collideType);
let box = new Sprite(ballImage, 0, 70, 10, 30, 'static');
```

If you think the Sprite constructor is able to do too much, you can just use it for less. Its flexibility means you can use it the way you want. Remember that it's not even strictly necessary to add any inputs to the Sprite constructor at all. The amount of valid use combinations that the Sprite constructor has isn't easily definable, but it doesn't need to be. Part of what makes JavaScript so great is that methods and constructors don't need to have a rigid set of valid inputs.

For the Sprite constructor I think it's pretty easy to remember the order of the inputs, which is the same regardless of the collider shape:

```
(animation, position, dimensions, colliderType)
                     width, height             // box
                       diameter                // circle
                  sideLength, polygonName      // regular polygons
```

However for SpriteAnimation atlases I went with the more standard "options in an object" approach which I think works well for something that has sooo many different options: {width, height, size, pos, line, x, y, frames, delay, rotation}. Imagine how bad this would be:

```js
//                                           x, y,   w, h, frames, delay, rotation)
sprite.addAni('imageFolder/spritesheet.png', 4, 6, null, null, 11, 50, 90); // BAD!!
```

The "options in an object" approach is great because the options can be in any order and it's easy to read what the numbers are defining.

```js
sprite.addAni('imageFolder/spritesheet.png', { pos: [4, 6], frames: 11, delay: 50, rotation: 90 });
```

Bhen designing the `Sprite` constructor I didn't want to impose upon beginners the necessity of learning object syntax or a bunch of magic constructor spells like `ImageSprite`, `BoxSprite`, `CircleSprite`, `BoxImageSprite`, `CircleImageSprite`, `ChainSprite`, `PolygonSprite` etc. 

If you're really dying to have something like this...

```js
new BoxSprite(x, y, w, h);
new CircleSprite(x, y, d);
new ChainSprite(x, y, lines);
new PolygonSprite(x, y, lines);
```

...then you could always add this to your code:

```js
window.BoxSprite = Sprite;
window.CircleSprite = Sprite;
window.ChainSprite = Sprite;
window.PolygonSprite = Sprite;
```

_BUT_ I think those constructor names would be misleading because a `Sprite` object can have its physics body swapped out or removed. A `BoxSprite` won't necessarily always have a box shape collider. In a student's game they might want the sprite to have a collider sometimes and sometimes not have a collider. The way I see it, its like if you had a `Legs` class you wouldn't want `RunningLegs`, `SwimmingLegs`, and `JumpingLegs` constructors, you just use a `Legs` object to do all those different actions. You may see the different collider shape types more akin to `CowLegs`, `ChickenLegs`, `GooseLegs`, etc. which is understandable but from a technical standpoint that's the wrong way to think about the `Sprite` class. Cow legs are really different from chicken legs and are NOT swap-able! A sprite is a sprite regardless of what collider shape its physics body has.

So anyway there's my super long explanation on why the `Sprite` constructor is the way it is. Hope you enjoyed it. 😅 

## Dev Log : October 13, 2022 : -s -ing -ed

I will be releasing v3.1.0, a big update to p5.play, soon! This update will contain changes to the input system. I'm sorry to make these changes kind of late in p5.play v3's development but I think it's important p5.play uses the same verb conjugations for all timing related functions.

I was inspired to make these changes because I'm adding a new paradigm for custom collide and overlap event handling that won't require the use of callback functions and can be used in `if` statements. This feature has been highly requested by my students!

In technical terms, single frame initiative timing functions will use present simple tense naming. Continuous timing functions will use present continuous tense naming. Single frame cessation timing functions will use past simple tense naming. For example `collides`, `colliding`, and `collided`. This will allow users greater control over customizing collision and overlap event response!

The past tense functions `pressed` and `held` will become alternatives to `released`. Their old functionality will be replaced by the new `presses` and `holds` functions. `presses` will return true on the first frame the user presses an input. `holds` will return true when the users holds an input for 12 frames (by default). The mouse functions for detecting hovering will be changed to `hovers`, `hovering`, and `hovered`.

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
`collides` returns true on the first frame a sprite collides with a target sprite, `colliding` returns true while a sprite collides with a target, and `collided` returns true on the frame when contact between the sprite and target end. `overlaps`, `overlapping`, and `overlapped` functions will be available too.

You all can thank my wife for these naming changes, she's an English teacher!
