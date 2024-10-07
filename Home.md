This wiki will guide you through the modding aspects of NULL/Nova Engine.

_**NOTE: I haven't touched the modding with this engine that much but the wiki will get updated overtime!**_
_**There will be also videos on my [YouTube Channel](https://www.youtube.com/@NULLErrorSonic) incase you don't like reading any text. There will be links on each page here to the appropriate video.**_

NULL Engine handles modding differently than Psych or Codename, since NULL Engine is made with Godot and not HaxeFlixel. Godot uses .pck for its resources/assets. These can however not be edited during runtime or in general without using an unpacker or editing them directly trhough source code. Luckily Godot allows us to use "resource packs" to load new stuff via ProjectSettins.load_resource_pack().

We can make use of resource packs to function as mods allowing us to have one instance of NULL Engine and loading mods with a lot of more stuff like new menus, completely new songs and all that. Though we can only load one mod at a time.

## Tutorials
- [Creating a new mod (For the built-in Mod Loader)](https://github.com/NULLSonic/NULLEngine/wiki/Creating-a-new-mod#mod-loader-version)
- [Creating a new mod (For source mods)](https://github.com/NULLSonic/NULLEngine/wiki/Creating-a-new-mod#source-mods-version)