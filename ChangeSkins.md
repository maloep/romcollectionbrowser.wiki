
Change the skin in Addon settings:

![./images/screen_addonsettings_general_2.2.0](./images/screen_addonsettings_general_2.2.0)

# Available RCB skins #
## Skins available via RCB ##
Atm these skins are available for RCB:
  * Estuary
  * Arctic.Zephyr
  * Confluence
  * Embuary

# Change skin #
In [Addon settings](AddonSettingsGeneral) you can choose to run RCB with any of the available RCB skins regardless what skin you are using as default skin in Kodi.

If you are using a Kodi skin that already ships RCB skin files you won't be able to change the RCB skin by default. This is because Kodi will always launch the skin files that it finds next to the skin, not the files that are shipped with the addon. Anyway, if you want to use another RCB skin than the one that is shipped with your Kodi skin you have to remove or rename the RCB specific files in the Kodi skin directory. Go to Kodis addon directory and search for the directory of the skin that you are using (Kodi/addons/skin.yourskin). Go to the 720p directory of your skin and remove or rename all files that start with "script-RCB..." and the file "script-Rom\_Collection\_Browser-main.xml".
