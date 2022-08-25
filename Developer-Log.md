## Dev Log : August 13, 2022 : The Importance of Documenting p5.play

I'm working on the reference documentation for the p5.play site over the past few days. So far I've made some real good progress! I created p5-mini to embed p5.js sketches with instance mode previews and even with 22 running on one page the performance is great.

I'm making these reference pages because documentation pages are such a big info dump and not a good way for beginners to learn about code libraries. I'm a Computer Science teacher myself so making these pages has been good fun.

When I first started teaching CS I constantly made the mistake of giving my students too much information at once. I learned that I have to give kids the minimum amount of information at each step in the learning process so they have space to think of questions and thus be more interested in seeking out answers. Teachers are storytellers in a sense. Giving too much info at once is ruining the story but going too slow/being too pedantic is boring too. I want my reference pages to be a super informative online textbook that people can use to interactively learn about p5.play at their own pace.

One of my major motivations for making p5.play v3, apart from the old versions being outdated, is so that I could provide young programmers the kind of extensive documentation that I wanted (but never got) from Apple when I tried to learn how to use their SpriteKit game engine for iOS. Objective-C had become a crusty old language by the beginning of 2014, so that certainly didn't help. But Apple's documentation was so awful that if I was a less ~~stubborn~~ determined person I probably would've quit programming altogether. I did end up realizing that SpriteKit was too slow and debugging was impossible (couldn't have more than a dozen debug sprites on the screen without it crashing or frame crawling) so I quit using it. I was duped by Apple's Developer's Conference videos of SpriteKit and I really should've tried Unity instead (their documentation and tutorials are great). Fortunately I didn't let that experience put me off programming in general though!

So anyways, whether the p5.play reference pages work for people is just as important as important to me as whether the code works. I'm still working on them but if you have any comments on what I have so far please let me know!

## Dev Log : August 14, 2022 : Why p5.play?

While I was working on p5.play v3 over the past few months I had a lot of time to think about why young students especially would benefit from learning p5.play before learning how to use Unity or Unreal Engine.

First of course, JavaScript is commonly taught in AP CS Principles and similar courses. JS is more versatile and a more modern language than C#.

Secondly, Unity is great for experienced programmers that can type out a bunch of code before testing it. Yet, beginners benefit from being able to easily test each line they write because they don't have trust in themselves that they're doing the right thing unless they can see it work. I've heard from my students with older computers that having to wait even a few seconds for Unity to compile C# and load their game over and over again really hurts the beginner dev experience. By comparison, the perceived immediacy with which p5.play runs is a huge asset.

Third is that students can just focus on the code. Everything in a p5.play sketch has to be created programmatically. Although I think having a simple level editor for placing sprites and sprite groups would be nice. I might work on that in the future.

## Dev Log : August 14, 2022 : New Logo

![old logo](https://p5play.org/v2/examples/assets/asterisk_normal0001.png)
↗️
<img src="https://p5play.org/logo.svg" width="256" />

The old p5.play logo was very cute and I'm still going to keep the little asterisk guy in the examples but I figured the old logo didn't really communicate what I'm trying to have p5.play v3 represent. I still want it to look fun but not too childish. p5.play has grown up a bit! The logo communicates with its shape that this version of p5.play has some more advanced features but it is simple too, using only two flat colors.

## Dev Log : August 25, 2022 : What is a Sprite? (more info)

A Sprite in p5.play is a container that can have visual components AND/OR a physics body.

The original p5.play used this design for the Sprite class as well and other modern game engines do too, even though the term "sprite" historically is more narrowly defined as a bit-map image that could move across a screen with hardware rendering. Kids don't have this preconception though.

As teachers we must always be willing to challenge our preconceptions about "how things should work" and be open to the possibilities of how things could work. JavaScript itself and its programming paradigms are not set in stone.

In this Dev Log I'm going to get really in-depth and technical about something that I think will be innate for kids learning p5.play: the flexibility of the Sprite constructor. It's a bit like how your grandparents had to be taught in-detail how to use an iPad but a three year old can unlock the screen and film themselves without even understanding the concept of a passcode... or numbers!

When young students want to create a sprite, the assumption I based p5.play's new design on is that they also want a collider, so creating a sprite adds a box collider to the sprite by default. Not a super radical design choice for a physics based game engine right?

On the first few [Sprite reference pages](https://p5play.org/learn/sprite.html) I have the mini-examples not use inputs in the Sprite constructor. I did that because multi-parameter constructors and functions, even rigid ones with only one set of valid inputs, require the user to memorize how inputs must be ordered or refer to documentation. They're inherently not as readable and beginner friendly as verbosely setting property values.

```js
let sprite = new Sprite();
sprite.width = 40;
sprite.height = 20;
```

p5.play seamlessly replaces the sprite's default box collider with a circle collider, behind the scenes in the diameter setter, if the user sets a diameter for the sprite.

```js
let sprite = new Sprite();
sprite.diameter = 50;
```

This was not possible a few years ago before JS property getters and setters were introduced!

The Sprite constructor can be used to define the collider because p5.play sprites don't need to have a p5.Image or SpriteAnimation

```js
let ball = new Sprite(x, y, d);
```

...and also an image or animation can be added to a sprite after it gets created.

```js
let ball = new Sprite(x, y, d);
ball.addImg(img);
```

But the Sprite constructor can also be used with a loaded image or animation, from which it can derive the width and height of the collider.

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

If you think the Sprite constructor is able to do too much, you can just use it for less. Its flexibility means you can use it the way you want. Remember that it's not even strictly necessary to add any inputs to the Sprite constructor at all.

The amount of different combinations of uses the Sprite constructor has isn't easily definable but it doesn't need to be. Part of what makes JavaScript so great is that methods and constructors don't need to have a rigid set of valid inputs.

For the Sprite constructor I think it's pretty simple to remember the order of the inputs, it goes: visuals, position, dimensions, then collider type.

However for SpriteAnimation atlases I went with the more standard "options in an object" approach which I think works well for something that has sooo many different options: {w, h, width, height, size, pos, line, x, y, frames, delay, rotation}.

```js
//                                           x, y, w,  h, frames, delay, rotation)
sprite.addAni('imageFolder/spritesheet.png', 4, 6, null, null, 11, 50, 90); // BAD!!
```

The "options in an object" approach is great because the options can be in any order and it's easy to read what the numbers are defining.

```js
sprite.addAni('imageFolder/spritesheet.png', { pos: [4, 6], frames: 11, delay: 50, rotation: 90 });
```

I didn't want to impose learning object syntax or a bunch of magic constructor words like `ImageSprite`, `BoxSprite`, `CircleSprite`, `BoxImageSprite`, `CircleImageSprite`, `ChainSprite`, etc... with all their myriad of different valid constructor arguments.

So there's my long explanation on why the `Sprite` constructor is the way it is.

## Dev Log : August 25, 2022 : getters and setters

ES5 getters and settters came out in 2009 but didn't really become popularly used until after ES6 classes came out in 2015. They're part of what makes JavaScript such a unique and powerful programming language so in p5.play v3 I've used them extensively.

One of my more interesting uses is for the custom draw function. Users can set custom draw functions for sprites like this:

```js
sprite.draw = () => {
  rect(0, 0, 30, 50);
};
```

The draw function can also be used to draw sprites in the p5.js draw loop:

```js
sprite.draw();
```

But yet, it's not getting and setting the same function! `sprite.draw` sets the user's custom `sprite._draw` function and `sprite.draw` gets the `sprite._display` function, which does some stuff before and after calling the default or user's custom `sprite._draw` function.

```js
// p5.play source

get draw() {
  return this._display;
}

set draw(val) {
  this._draw = val;
}
```

In previous versions of p5.play custom draw functions for sprite were achieved by having the user actually set the `sprite.draw` property but then use `drawSprite(sprite);` which used the private `sprite.display` function for displaying the sprite which is a bit more cumbersome by comparison.

Another clever use of getters and setters is with the `ani` property. Here's the old paradigm for changing the sprite's animation:

```js
sprite.changeAnimation('jump');
```

And here's the new paradigm:

```js
sprite.ani = 'jump';
```

Isn't that cool? Using getters and setters in this way broke my old perception I had from using Java that functions were for doing stuff and properties were for storing stuff. In JavaScript that's not how a class has to work!
