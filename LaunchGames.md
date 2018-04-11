

# Launch games #
If you select a game in RCB it will try to launch the game with the configured emulator or the standalone game itself. In case of emulator rom files you have to setup and configure the emulator first. Find out how to launch the emulator per command line and try out if this works without Kodi and RCB. In RCB you can configure emulator settings in [Edit Rom Collection dialog](EditRomCollectionLaunchGames).

# Launch Games with Kodis builtin Retroplayer #
Newest Kodi versions (starting with Leia) have builtin Emulator support. See [Kodi Game page](http://kodi.wiki/view/Kodi_Game) for more details.

To use Retroplayer in RCB, just enable it in [Edit Rom Collection](EditRomCollectionLaunchGames#use-retroplayer).

# Launch games in solo mode #
Solo mode means that RCB tries to quit Kodi before it launches the emulator. This is useful on small machines where running Kodi and the emulator at the same time may cause performance issues. After you quit the emulator Kodi will be restarted and automatically returns to RCB. You can turn this feature on/off in [Edit Rom Collection dialog](EditRomCollectionLaunchGames).

This mechanism invokes a batch (Windows) or bash (Linux) file. When you run a game in solo mode for the first time the batch (or bash) file will be copied to RCBs userdata folder (userdata/addon\_data/script.games.rom.collection.browser). Linux only: make sure the file applaunch.sh is executable. If you have problems with launching the emulator or returning to Kodi please check the commands in the file applaunch.bat (Windows) or applaunch.sh (Linux). You must be able to execute the command that is used to launch Kodi on a command line.

Returning to RCB is done with a service addon. There is an additional addon called "Rom Collection Browser Service" that you have to install to use this functionality. You will find it in the Service category of Kodis addon browser.
