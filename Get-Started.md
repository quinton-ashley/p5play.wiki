For information about how to program with p5play go to: [p5play.org][]

## Local/Offline p5play Development

This guide is for users that would like to use p5play v3 in their own projects locally, without the use of an online code editor. This takes a bit of time to setup but when you're done you will have a much smoother and faster development experience compared to using online editors.

## Use p5play with VSCode

If you have a Chromebook, here's how you can us VSCode.

https://code.visualstudio.com/blogs/2020/12/03/chromebook-get-started

Use the p5play extension for Visual Studio Code!

https://marketplace.visualstudio.com/items?itemName=quinton-ashley.p5play-vscode

## Use p5lay with npm

If you'd like to use p5play with npm simply use the p5play starter template! npm (node package manager) is a hub for all JavaScript packages and understanding the basics of how to use it is an important part of the JS development experience. I recomend using this starter template:

https://github.com/quinton-ashley/p5play-template

## Use p5play without npm

I recommend using the p5play starter template instead! But if you can't use npm for some reason, here's a guide for how to run p5play on your locally without using npm.

1. Install [Visual Studio Code][].

2. Create a new folder for your p5play game project.

3. Download [p5.js](http://p5js.org/download/), [Planck.js](https://p5play.org/v3/planck.min.js) as well as [p5play.js](https://p5play.org/v3/p5play.js). Copy these files into your project folder.

4. Create a new file called "index.html" from scratch and copy/paste this code into it. The scripts must be loaded in the correct order for p5play to work.

```html
<!DOCTYPE html>
<html>
	<head>
		<title>p5play Example</title>
		<script src="p5.min.js"></script>
		<script src="p5.sound.min.js"></script>
		<script src="planck.min.js"></script>
		<script src="p5play.js"></script>
		<script src="sketch.js"></script>
	</head>
	<body></body>
</html>
```

5. Create a new file called "sketch.js" and copy/paste this code into it.

```js
function setup() {
	createCanvas(800, 400);
	new Sprite();
}

function draw() {
	background(255, 255, 255);
}
```

6. Install the [Live Server extension][] for Visual Studio Code.

7. Right click on your "index.html" file and click "Open with Live Server".

8. If a box shaped sprite appears on the webpage you are all set! Go on the [p5play website][] to learn more about how to use p5play.

[p5.js]: http://p5js.org/get-started/
[p5play.org]: https://p5play.org/
[introtojs]: https://github.com/quinton-ashley/IntroToJS
[p5play website]: https://p5play.org
[visual studio code]: https://code.visualstudio.com/
[npm]: https://nodejs.org/
[live server extension]: https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer
