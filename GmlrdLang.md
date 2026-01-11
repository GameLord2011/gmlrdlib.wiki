# GmlrdLang, an alternative language system for Minecraft

This is a translation system made to combat [MC-265322](https://bugs.mojang.com/browse/MC/issues/MC-265322), a client exploit that allows servers to see what mods you have. There are some... more elegant ways to do this (see [net.wurstclient.WurstTranslator](https://github.com/Wurst-Imperium/Wurst7/blob/master/src/main/java/net/wurstclient/WurstTranslator.java)), but I wanted to make my own for multi-mod use with some fancier things, such as fallbacks, dynamic keys, and some other fancy things. (Open an error if you see something that's missing.)

# Usage

> Gmlrdlang sounds cool, but how do I use it??????

Don't worry if you have that question, it'll be answered in a jiffy¹! But first, here are some things you should know:

* Though gmlrdlang is intended as a translaton system, it's not a drop-in replacement for Minecraft's translation system, and probably never will be
* Also, GmlrdLib is a client library for now.

Okay, now we get to using it. There is an implementation in the main entrypoint, and it should be self-explanitory. You call `addToLanguageSet` with the arguments of a Map in the form of String (langCode), String[][] (String[] 1 is normal translatables, String[] 2 is for identifiers.) That's really it.

---
¹Jiffy - /ˈjifē/ **informal noun** _a moment_ Usage: "We'll be back in a jiffy!"
