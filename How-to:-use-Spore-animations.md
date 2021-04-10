It is possible to use Spore animations for creature abilities, vignettes and cut-scenes. When trying to do it for the first time, however, it can be a bit confusing.

If you have ever modded Spore, you will have seen a folder called `animations~`. Even though it contains many more things, the name is pretty clear: it contains animations. And fortunately for us, most of them have names that let us easily recognise them: it's clear that `com_bite_lvl02.animation` is the animation for the level 2 *Bite* ability.

But if you go to the file that defines the *Bite 2* ability, you won't see that animation name anywhere; instead, all properties that talk about animations have hexadecimal numbers as their values.

### The TLSA file

The answer to this is the **Animation List**, which is just a `.tlsa` file. These files (there's one for core Spore, another for Creepy and Cute, another for GA) contain a bunch of entries which define certain properties of animations and, more importantly, **asign an ID** for them. If you want to use `com_bite_lvl02.animation` in your ability, then find `com_bite_lvl02` in the text. You will see something like this:
```
anim 0x044DDEA7
	endMode 0
	allowLocomotion true

	choice
		animation "_final/creature/com_bite_lvl02"
	end
end
```

`0x044DDEA7` is the TLSA entry ID that must be used to call that animation. That is what is used in the *Bite 2* ability.

`endMode` has three possible values:
 - `0`: The animation doesn't repeat, it's played once.
 - `1`: The animation loops indefinitely.
 - `2`: The animation plays and then holds on the final frame indefinitely, useful for Death animations.

### Custom animations, custom TLSAs

Foruntately for everyone, Spore accepts all `.tlsa` files, no matter where they are. If you want to create a mod that adds new animations, you must create a new `.tlsa.tlsa_t` file so you can reference that animation. And in order to make it compatible with other mods:
 - Your `.tlsa.tlsa_t` file must have a unique name to avoid name conflicts with other mods. You can use your mod name (but no whitespaces!)
 - Your `.tlsa.tlsa_t` file must only contain the animations you add. It's okay to look at the existing `.tlsa` files for reference, but don't copy all their contents; just add the new animations your mod has.