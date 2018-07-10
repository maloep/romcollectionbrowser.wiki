To edit your Rom Collections just fade in the options menu (pressing LEFT in vertical game lists and UP in horizontal game lists) and select "Edit Rom Collection". You can edit all your Rom Collections in this dialog and changes to all Rom Collections will be saved if you select "Save changes".

All Rom Collection specific configuration is stored in the file "config.xml". You will find this file in your userdata folder in "addon\_data/script.games.rom.collection.browser".

See sub sections for more details
  * [Import games](EditRomCollectionImportGames)
  * [Import game data](EditRomCollectionImportGameData)
  * [Artwork](EditRomCollectionArtwork)
  * [Browse games](EditRomCollectionBrowseGames)
  * [Launch games](EditRomCollectionLaunchGames)

# Save Config #
Saves all changes to all Rom Collections that you made in this dialog.

When saving your configuration RCB will delete and recreate the Rom Collection configuration section in config.xml. Because of this it can happen that the ordering of Rom Collections changes after you have edited the config via this dialog.

Note: With this dialog RCB only supports 1 Rom path (with several extensions) per Rom Collection! If you have edited your config manually and added different paths to your roms per Rom Collection, all pathes besides the first one will be lost.

# Add Rom Collection #
Launches the wizard to add a new Rom Collection. See section [Configuration Wizard](ConfigurationWizard) for more information. The new Rom Collections will be added to your configaration as soon as you finish the config wizard. You don't need to save changes.

# Remove Rom Collection #
Launches a dialog to select the Rom Collection to delete and the removal option. "Remove Rom Collection" has two modes: "Remove games and configuration" or "Remove games only". Both modes will remove all game relevant data from RCBs database. First mode will also remove the Rom Collection entry from RCBs configuration file. The selected Rom Collection will be removed immediately. You don't need to save changes.

# Cancel #
Closes this dialog without saving any changes. Please note: the actions "Add Rom Collection" and "Remove Rom Collection" automatically save the config file. This can not be undone with the "Cancel" button.