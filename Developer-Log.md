## Dev Log : August 13, 2022

I'm working on the reference documentation for the p5.play site over the past few days. So far I've made some real good progress! I created p5-mini to embed p5.js sketches with instance mode previews and even with 22 running on one page the performance is great.

I'm making these reference pages because documentation pages are such a big info dump and not a good way for beginners to learn about code libraries. I'm a Computer Science teacher myself so making these pages has been good fun.

When I first started teaching CS I constantly made the mistake of giving my students too much information at once. I learned that I have to give kids the minimum amount of information at each step in the learning process so they have space to think of questions and thus be more interested in seeking out answers. Teachers are storytellers in a sense. Giving too much info at once is ruining the story but going too slow/being too pedantic is boring too. I want my reference pages to be a super informative online textbook that people can use to interactively learn about p5.play at their own pace.

One of my major motivations for making p5.play v3, apart from the old versions being outdated, is so that I could provide young programmers the kind of extensive documentation that I wanted (but never got) from Apple when I tried to learn how to use their SpriteKit game engine for iOS. Objective-C had become a crusty old language by the beginning of 2014, so that certainly didn't help. But Apple's documentation was so awful that if I was a less ~~stubborn~~ determined person I probably would've quit programming altogether. I did end up realizing that SpriteKit was too slow and debugging was impossible (couldn't have more than a dozen debug sprites on the screen without it crashing or frame crawling) so I quit using it. I was duped by Apple's Developer's Conference videos of SpriteKit and I really should've tried Unity instead (their documentation and tutorials are great). Fortunately I didn't let that experience put me off programming in general though!

So anyways, whether the p5.play reference pages work for people is just as important as important to me as whether the code works.

## Dev Log : August 14, 2022

While I was working on p5.play v3 over the past few months I had a lot of time to think about why young students especially would benefit from learning p5.play before learning how to use Unity or Unreal Engine.

First of course, JavaScript is commonly taught in AP CS Principles and similar courses. JS is more versatile and a more modern language than C#.

Secondly, Unity is great for experienced programmers that can type out a bunch of code before testing it. Yet, beginners benefit from being able to easily test each line they write because they don't have trust in themselves that they're doing the right thing unless they can see it work. I've heard from my students with older computers that having to wait even a few seconds for Unity to compile C# and load their game over and over again really hurts the beginner dev experience. By comparison, the perceived immediacy with which p5.play runs is a huge asset.

Third is that students can just focus on the code. Everything in a p5.play sketch has to be created programmatically. Although I think having a simple level editor for placing sprites and sprite groups would be nice. I might work on that in the future.
