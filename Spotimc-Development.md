Please follow these steps in order to set up a development environment for Spotimc:

1. Run the following command inside your `userdata/addons` folder:
   `git clone --recursive https://github.com/mazkolain/spotimc.git script.audio.spotimc`
   * Check [this page](http://wiki.xbmc.org/index.php?title=userdata) if you can't find your userdata folder.
   * If you previously installed Spotimc, you will need to remove that folder before the clone.
2. The cloned version of the repo will be missing some binary dependencies. You can copy them from the latest installation zip file:
   * The required libspotify dll's, under `/resources/dlls`.
   * A valid application key issued by Spotify. You can get one at https://developer.spotify.com/technologies/libspotify/keys/. Once you have the application key, paste it into the file `/resources/libs/spotimcgui/appkey.py` (appkey.py-template explains how to integrate your key).
3. And that's it. Happy hacking!