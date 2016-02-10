This page describes long time issues that have not been fixed yet and often require fixing a third-party library first.

* [Scrolling through the playlist queue doesn't work with WebKitGtk 2.4.8](#scrolling-through-the-playlist-queue-doesnt-work-with-webkitgtk-248)
* [Main content of window does not load after logging in](#main-content-of-window-does-not-load-after-logging-in)
* [Similar Artist Pictures on Album Pages are stretched](#similar-artist-pictures-on-album-pages-are-stretched)
* [Missing HiDPI support](#user-content-missing-hidpi-support)

Scrolling through the playlist queue doesn't work with WebKitGtk 2.4.8
----------------------------------------------------------------------

* **Affected systems:** All systems with **WebKitGtk 2.4.8**, e.g. *Ubuntu 14.04 LTS Trusty Tahr* and its derivatives including *elemantary OS Freya* and *Linux Mint 17*. 
* **Fixed in:** The issue seems not to occur in **WebKitGTK 2.6.2** (*Ubuntu 15.04*, *Debian Jessie*, *Fedora 22* and newer).
* **Recommendation:** Upgrade to WebKitGTK 2.6.2 or newer.
* **Bug reports:** [tiliado/nuvola-app-google-play-music#10](https://github.com/tiliado/nuvola-app-google-play-music/issues/10) and [tiliado/nuvolaplayer#206](https://github.com/tiliado/nuvolaplayer/issues/206).


It is possible to scroll through the main screen, but when the playlist is opened it doesn't get it's own scrollbar and the biggest part of the playlist is outside of the window and can't be reached.

![image](https://cloud.githubusercontent.com/assets/6106225/12769979/b5247506-ca1c-11e5-90bf-ffc965dfd454.png)

Main content of window does not load after logging in
-----------------------------------------------------

*Status: Bug report forwarded to the WebKitGtk developers, waiting for the fix.*

The main content doesn't sometimes load properly on some systems. It was find out that the issue is reproducible in the WebKiGTK+ MiniBrowser debugging tool, so it's likely a bug in the WebKitGTK+ web rendering library rather than in Nuvola Player.

* [Nuvola Player bug report](https://github.com/tiliado/nuvola-app-google-play/issues/1)
* [WebKitGTK+ bug report](https://bugs.webkit.org/show_bug.cgi?id=140430)

![](https://cloud.githubusercontent.com/assets/631178/5414758/75059a7a-81d6-11e4-84b5-a3a28c953f5c.png)

Similar Artist Pictures on Album Pages are stretched
---------------------------------------------------

*Status: The problem seems to be fixed in libwebkitgtk-3.0.0 version 2.4.8-1.*

If you are on an album page and Google Music shows related/similar artists at the bottom, their images are vertically stretched to the full size of the Nuvola Player's window. The error happens only on album pages. If you look at an artist page, the related artist pictures looks fine.

![](https://cloud.githubusercontent.com/assets/630500/5873985/17a1d392-a2fd-11e4-95f1-ff9de0a7f42e.png)

* [Nuvola Player bug report](https://github.com/tiliado/nuvolaplayer/issues/72)
* [WebKitGTK+ bug report](https://bugs.webkit.org/show_bug.cgi?id=140823)


Missing HiDPI support
---------------------

*Status: Upstream bug tracker already contains bug report for this issue, waiting for the fix.*

Report from user: 'When it first starts loading Google Play Music, it uses the retina imagery (visible in the Google play logo in the top left), but by the time it starts loading the progress bar, it goes back to the "correct size but blurry" behavior.'

* [Nuvola Player bug report](https://github.com/tiliado/nuvolaplayer/issues/92)
* [WebKitGTK+ bug report](https://bugs.webkit.org/show_bug.cgi?id=141782)