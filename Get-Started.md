## Quick Start

The fastest way to use p5play in your own projects is by using an online code editor.

Visit [p5play.org](https://p5play.org/) and scroll to the "No Installation Required" section.

## Using p5play with VSCode

I highly recommend using p5play with [Visual Studio Code](https://code.visualstudio.com/).

- it's free, no storage limits or fees
- available on all platforms, [even Chromebooks](https://code.visualstudio.com/blogs/2020/12/03/chromebook-get-started)
- provides intelligent code completion and error checking
- provides hover-over documentation
- has a built-in terminal and git support
- its an industry standard tool

Using VSCode might take some time to set up, but it's worth it!

[Download Visual Studio Code](https://code.visualstudio.com/download), then add the [p5play VSCode extension](https://marketplace.visualstudio.com/items?itemName=quinton-ashley.p5play-vscode).

Use the extension to easily create a new p5play project:

1. In VSCode's menu, select view then click "Command Palette..."
2. You should see the Command Palette appear, type "p5play" into it
3. From the list of options that appear, select "p5play: New Project"
4. Create or choose an empty folder to put your project in.
5. Start coding!

The [p5play-template](https://github.com/quinton-ashley/p5play-template) folder contains a basic p5play project that can be used as a starting point for your own projects.

Installing the p5play VSCode extension will also install [Live Server](https://github.com/quinton-ashley/p5play-template). This extension enables you to run your projects in a web browser. Click "Go Live" in the bottom right corner of VSCode to start the server.

Upload your sketches to the internet for free using GitHub Pages, check out this video from The Coding Train (Dan Shiffman) on how to do it!
https://www.youtube.com/watch?v=ZneWjyn18e8

## Using p5play with npm

If you want to be able to easily update to the latest version of p5play locally, install [bun](https://bun.sh/) or [nodejs+npm](https://nodejs.org). Then in the file menu hover over "Terminal" and select "New Terminal". In your p5play project folder run `bun update` or `npm update`.
