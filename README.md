<p align="center">
	<img src="res/icon_animated.png" width="96" alt="BTRoblox++">
</p>

BTRoblox++
==========

A fork of [BTRoblox](https://github.com/AntiBoomz/BTRoblox) by AntiBoomz, kept working on the new Roblox site and with a few extras on top. Made with AntiBoomz's OK. All the original features are still here; this fork only fixes what broke and adds some new stuff.


What's new in 3.7.3
-------------------

* Server regions no longer flash "Loading" and then disappear on busy servers
* Fixed a "disconnected port" error in the background script


What's new in 3.7.2
-------------------

**Fixes for the new Roblox site**
* Profiles use the BTRoblox layout again instead of showing every section twice
* The "More" button on profiles works again
* Remove Accessory Limits works with the new avatar editor (wear more than 3 hats again)
* Fixed "args is not iterable" errors in Chrome and Edge
* Added server regions Roblox started using (Paris, Chicago, Warsaw)

**New stuff**
* **Server picker:** "Join Best Ping" and "Join Smallest Server" buttons on game pages
* **Server info:** ping, FPS and region on every server card (on by default, change it in settings)
* **Theme picker:** pick a theme and an accent color in settings, including a rainbow mode
* New rainbow icon and an animated logo in the settings popup


Install
-------

BTRoblox++ isn't on the Chrome Web Store, so you load it yourself. It takes a minute:

1. Download `BTRobloxPlusPlus-3.7.3.zip` from the [Releases](../../releases) page and unzip it somewhere you won't delete it.
2. Open `chrome://extensions` (or `edge://extensions` in Edge).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and pick the unzipped folder (the one with `manifest.json` in it).
5. If you also have the store version of BTRoblox, turn that one off so they don't fight.

To update, unzip the new version over the old folder and click the reload arrow on the extension.

Settings are in the BTRoblox++ popup: click the extension icon, or open Roblox's settings menu.


Notes
-----

* Tested on Edge (Chromium). Firefox isn't tested yet.
* Server regions come from a list of known Roblox IP ranges. Full servers can't be looked up, and a few new ranges still show as "Unknown".
* Found a bug? Open an issue on this repo and say which page it happened on.


Credits
-------

BTRoblox was made by [AntiBoomz](https://github.com/AntiBoomz). The Roblox web API notes that used to be in this README are still in the [original repo](https://github.com/AntiBoomz/BTRoblox#readme).

BTRoblox++ changes by [DDr4g0](https://github.com/DDr4g0).
