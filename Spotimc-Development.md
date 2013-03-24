Please follow these steps in order to set up a development environment for Spotimc:

1. Clone the Spotimc's git repository to `/userdadata/addons/script.audio.spotimc` folder.
   * Check [this page](http://wiki.xbmc.org/index.php?title=userdata) if you can't find your userdata folder.
   * If you previously installed Spotimc, you will need to remove that folder before the clone.
2. The cloned version of the repo will be missing some binary dependencies. You can copy them from the latest installation zip file:
   * The required libspotify dll's, under `/resources/dlls`.
   * The CherryPy python EGG under `/resources/libs/CherryPy.egg`.
   * A valid application key issued by Spotify. You can get one at https://developer.spotify.com/technologies/libspotify/keys/. Once you have the application key, paste it into the file `/resources/libs/spotimcgui/appkey.py` (appkey.py-template explains how to integrate your key).
3. You'll also have to manually build some python eggs (since the ones on the zip file may be potentially outdated):
   * You can get the source files from the following locations:
      * PyspotifyCtypes: https://github.com/mazkolain/pyspotify-ctypes
      * PyspotifyCtypesProxy: https://github.com/mazkolain/pyspotify-ctypes-proxy
      * XbmcSkinUtils: https://github.com/mazkolain/xbmc-skinutils
      * TaskUtils: https://github.com/mazkolain/taskutils
   * Build them running their respective build scripts: `setup.py bdist_egg`. Then copy the resulting files under `/dist` to `/resources/libs`.
   * Don't forget to remove the python and package version information from the filename. E.g.: `PyspotifyCtypes-0.4-py2.6.egg` > `PyspotifyCtypes.egg`.
4. And that's it. Happy hacking!