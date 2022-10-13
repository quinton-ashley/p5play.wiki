Before you start using p5.play you should be familiar with [p5.js][] and JavaScript. If you're a total beginner I recommend trying my free [IntroToJS][] course.

You can find interactive examples and documentation at [p5play.org][].

## Quick Start

You can use this [template sketch](https://editor.p5js.org/quinton-ashley/sketches/szN_XdV5O) for the online p5.js editor to quickly start making your own games with p5.play.

## CDN links

You can easily use p5.play on your own website by adding the following script tags to your html within the head or body tag.

```html
<!-- Version 3 -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.4.2/p5.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.4.2/addons/p5.sound.min.js"></script>
<script src="https://p5play.org/v3/planck.min.js"></script>
<script src="https://p5play.org/v3/p5.play.js"></script>
```

```html
<!-- Version 2 (Legacy) -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.4.2/p5.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.4.2/addons/p5.sound.min.js"></script>
<script src="https://p5play.org/v2/p5.play.js"></script>
```

## Local/Offline p5.play Development

This guide is for users that would like to use p5.play v3 in their own projects locally, without the use of an online code editor. This takes a bit of time to setup but when you're done you will have a much smoother and faster development experience compared to using online editors.

## Part 1 *(without NPM)*

1. Install [Visual Studio Code][].

2. Create a new folder for your p5.play game project.

3. Download [p5.js](http://p5js.org/download/), [Planck.js](https://p5play.org/v3/planck.min.js) as well as [p5.play.js](https://p5play.org/v3/p5.play.js). Copy these files into your project folder.

4. Open from the empty example included in the p5.js complete distribution and link Planck.js and p5.play.

```html
<script src="planck.min.js"></script>
<script src="p5.play.js"></script>
```

4. *OR* Create a new file called "index.html" from scratch and copy/paste this code into it.

```html
<!DOCTYPE html>
<html>
   <head>
     <title>p5.play Example</title>
     <script src="p5.min.js"></script>
     <script src="p5.sound.min.js"></script>
     <script src="planck.min.js"></script>
     <script src="p5.play.js"></script>  
     <script src="sketch.js"></script>
   </head>
   <body>
   </body>
</html>
```

_Scroll down for Part 2_

## Part 1 *(with NPM)*

1. Install [Visual Studio Code][] and [npm][]. The nodejs package manager (npm) is a command line tool that helps JavaScript developers easily keep their code libraries updated.

2. Create a new folder for your p5.play game project.

3. Use the following commands in a Windows PowerShell or macOS/linux Terminal window. `cd` is the command for changing directories (folders).

```zsh
cd path/to/your/ProjectFolder
npm i p5.js
npm i planck
npm i p5.play
```

4. Create a new file called "index.html" from scratch and copy/paste this code into it.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>p5.play Example</title>
  </head>
  <body>
    <script src="node_modules/p5/lib/p5.min.js"></script>
    <script src="node_modules/p5/lib/addons/p5.sound.min.js"></script>
    <script src="node_modules/planck/dist/planck.min.js"></script>
    <script src="node_modules/p5.play/p5.play.js"></script>
    <script src="sketch.js"></script>
  </body>
</html>
```

## Part 2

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

8. If a square appears on the webpage you are all set! Go on the [p5.play website][] to see examples.

9. Optionally you can [download all the p5.play examples](https://github.com/molleindustria/p5.play/archive/refs/heads/gh-pages.zip).

[p5.js]: http://p5js.org/get-started/
[p5play.org]: https://p5play.org/
[IntroToJS]: https://github.com/quinton-ashley/IntroToJS
[p5.play website]: https://p5play.org
[Visual Studio Code]: https://code.visualstudio.com/
[npm]: https://nodejs.org/
[Live Server extension]: https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer