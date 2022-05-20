p5.play v3 (currently in BETA!) will use [planck.js](https://piqnt.com/planck.js/) behind the scenes for physics calculations. Planck is a powerful and fast 2D physics library but it is unnecessarily complicated to use, especially for beginners. My goal with p5.play v3 is to have it be even simpler than v2 to use but to also have more features that users want!
 
> (Note: the examples use p5.play v3 BETA, which is not finalized yet!)

- use ~3x the amount of sprites on screen as p5.play v2 while maintaining high frame rates! ([drop example](https://molleindustria.github.io/p5.play/examples/v3.html?fileName=drop.js))
- create polygon colliders, like hexagons, by using line lengths and angles ([hexagon example](https://molleindustria.github.io/p5.play/examples/v3.html?fileName=hexagon.js) + [polygons example](https://molleindustria.github.io/p5.play/examples/v3.html?fileName=polygons.js))
- create chain colliders, by using line lengths and angles, to create angled floors and walls ([tumbler example](https://molleindustria.github.io/p5.play/examples/v3.html?fileName=tumbler.js))
- collisions work on rotated bodies
- no collider tunneling, objects can not go through walls ([tunneling example](https://molleindustria.github.io/p5.play/examples/v3.html?fileName=tunneling.js))
