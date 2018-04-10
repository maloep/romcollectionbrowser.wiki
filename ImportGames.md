

Before you can browse or launch any games in RCB you have to import them to RCBs local database. During import RCB will scan your rom folders and data folders and/or scrapes several web sites and imports all game relevant data into its database. Only the path to the rom files are imported, not the files itself. If you delete or move the files after importing, RCB can't find them anymore.

RCB will ask you to import games after you have run through the configuration wizard. Or you can just launch the context menu (pressing "C" on the keyboard or "Menu" on the remote) and select "Import Games".

On every game import RCB will show an import options dialog that lets you adjust the most important import settings. You can configure in Addon settings if you want to see this dialog or want to use the deafult settings from config.xml.

<img src="./images/screen_importoptions_2.2.0.jpg">

# Select Rom Collection #
You can select to import games only for one certain Rom Collection or for all Rom Collections. If you choose to import all Rom Collections the selected settings will be used for all of your Rom Collections.

# Scrape in background (exit RCB) #
If you activate this option, RCB will exit and start a scrape process outside of RCB. The scrape process will run in the background, just showing the typical progress dialog that you know from other import processes in Kodi. The import will use the default scrapers that are configured in config.xml for each Rom Collection.

If you want to cancel the current import, just launch RCB and it will ask you to cancel the current import. After this you are able to launch RCB again.

# Scraper #
Option to overwrite the default scraper from config.xml. If you have selected "All Rom Collections" in Rom Collection selector you can use the option "Use configured default scraper" to use the default scrapers configured in config.xml. You can also set a specific scraper that is used for the selected Rom Collection or All Rom Collections.

# Import #
This will start the import process. If you encounter any errors or miss some game infos after import, check Kodis logfile. Search for any occurance of "RCB\_ERROR" or "RCB\_WARNING" to see what is missing. RCB will also create three text files ("scrapeResult\_missingArtwork.txt" and "scrapeResult\_missingDesc.txt" and "scrapeResult\_possibleMismatches.txt") with information about missing or inaccurate data. You will find these files in RCBs userdata directory.

If you add new data to one of your rom collections you can use "Import Games" as often as you like. By default RCB will skip your already imported games and just checks for new games or games that could not be imported during previous scans.

Check the import options in [Addon Settings](AddonSettingsImportGames) and [Edit Rom Collection Dialog](EditRomCollectionImportGames) to see how you can influence RCBs scrape process.