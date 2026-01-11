> Gmlrdlang sounds cool, but how do I use it??????

Don't worry if you have that question, it'll be answered in a jiffy¹! But first, here are some things you should know:

* Though gmlrdlang is intended as a translaton system, it's not a drop-in replacement for Minecraft's translation system, and probably never will be
* Also, GmlrdLib is a client library for now.

Okay, now we get to using it. There is an implementation in the main entrypoint, and it should be self-explanitory. You call `addToLanguageSet` with the arguments of a Map in the form of String (langCode), String[][] (String[] 1 is normal translatables, String[] 2 is for identifiers.) That's really it.

---
¹Jiffy - /ˈjifē/ **informal noun** _a moment_ Usage: "We'll be back in a jiffy!"