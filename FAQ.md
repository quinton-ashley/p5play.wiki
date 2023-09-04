## My school firewall is blocking p5play.org!

If the p5play library can't be loaded, it may be because your school firewall is blocking the p5play.org domain. This is likely because the domain has "play" in the name and many school firewalls block online gaming websites. Contact your school's network administrator to whitelist it. In the meantime you can use this CDN link to the p5play library, but note that it doesn't get updated as often!

```html
<script src="https://cdn.jsdelivr.net/npm/p5play@3/planck.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/p5play@3/p5play.js"></script>		
```

## How do I remove the "made with p5play" intro loading screen?

Similar to Unity, with the free version of p5play there is no way to replace or remove the "made with p5play" intro loading screen. I think that's a fair deal since you get to use the software for free. If people like your game they can look up p5play and learn how to make their own games!

In the future though, p5play Patreon members will have the option to remove/replace the intro loading screen.

Note that even when given the option to remove the "made with Unity" and similar intros, many professional game developers choose to keep it in their game as a way of crediting the game engine developers.

## Is p5play's `kb` input system compatible with non-QWERTY keyboards?

Yes! Some keyboards don't start with QWERTY on the top row, such as French AZERTY keyboards. Modern browsers map other keyboard layouts to the standard English QWERTY layout.

That means in p5play the special `up`, `down`, `left`, `right` properties of `kb` that correspond to WASD on QWERTY keyboards, correspond to ZQSD on French AZERTY keyboard. This can be disabled by setting `p5play.standardizeKeyboard` to false. See [MDN's KeyboardEvent code documentation](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/code) for more info.
