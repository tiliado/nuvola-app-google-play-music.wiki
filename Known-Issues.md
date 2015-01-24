This page describes long time issues that have not been fixed yet and often require fixing a third-party library first.

* [Main content of window does not load after logging in](#main-content-of-window-does-not-load-after-logging-in)
* [Similar Artist Pictures on Album Pages are stretched](#similar-artist-pictures-on-album-pages-are-stretched)

Main content of window does not load after logging in
-----------------------------------------------------

*Status: Bug report forwarded to the WebKitGtk developers, waiting for the fix.*

The main content doesn't sometimes load properly on some systems. It was find out that the issue is reproducible in the WebKiGTK+ MiniBrowser debugging tool, so it's likely a bug in the WebKitGTK+ web rendering library rather than in Nuvola Player.

* [Nuvola Player bug report](https://github.com/tiliado/nuvola-app-google-play/issues/1)
* [WebKitGTK+ bug report](https://bugs.webkit.org/show_bug.cgi?id=140430)

![](https://cloud.githubusercontent.com/assets/631178/5414758/75059a7a-81d6-11e4-84b5-a3a28c953f5c.png)

Similar Artist Pictures on Album Pages are stretched
---------------------------------------------------

*Status: Bug report forwarded to the WebKitGtk developers, waiting for the fix.*

If you are on an album page and Google Music shows related/similar artists at the bottom, their images are vertically stretched to the full size of the Nuvola Player's window. The error happens only on album pages. If you look at an artist page, the related artist pictures looks fine.

![](https://cloud.githubusercontent.com/assets/630500/5873985/17a1d392-a2fd-11e4-95f1-ff9de0a7f42e.png)

* [Nuvola Player bug report](https://github.com/tiliado/nuvolaplayer/issues/72)
* [WebKitGTK+ bug report](https://bugs.webkit.org/show_bug.cgi?id=140823)
