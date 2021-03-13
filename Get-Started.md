Before you start you should be at least vaguely familiar with [p5.js](http://p5js.org/get-started/) or JavaScript.

1. Download and set up code editor of your choice like [Atom](https://atom.io/), [Sublime Text](https://www.sublimetext.com/) or [Brackets](http://brackets.io/).

2. Download [p5.js](http://p5js.org/download/). Also you'd need p5.play.js that you can download from : hhttps://github.com/molleindustria/p5.play/archive/master.zip Download and extract it to a folder. Then you have to copy the /p5.play-master/lib/p5.play.js place it in the main folder with the p5.js libraries ( also you could add in the addons folder).

3. Open from the empty example included in the p5.js complete distribution and link p5.play in the `<head>`
 
`<script src="p5.play.js" type="text/javascript"></script>`

Or you can create an html page (e.g. index.html) from scratch:
```
<!DOCTYPE html>
<html>
   <head>
     <title>p5.play Example</title>
     <!-- link p5.js and its addons like p5.dom.js or p5.sound.js -->
     <script src="lib/p5.js" type="text/javascript"></script>
     <!-- link p5.play.js -->
     <script src="lib/p5.play.js" type="text/javascript"></script>  
     <!-- link your javascript sketch -->
     <script src="sketch.js" type="text/javascript"></script>
   </head>
   <body>
   </body>
</html>
```

4. Create a js project (e.g. sketch.js) and run it:

```
function setup() {
  createCanvas(800,400);
  createSprite(400, 200, 50, 50);
}

function draw() {
  background(255,255,255);  
  drawSprites();
}
```

If a square appears you are all set!
