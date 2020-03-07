The default **fs_homepath** has been changed to `%userprofile%\Documents\ETLegacy` (Windows) and `$HOME/.etlegacy` (Linux and Mac OS X).

> ET: Legacy no longer requires the genuine `mp_bin.pk3` in the `etmain` folder.

## Introduction

Unlike vanilla ET, on Windows ET: Legacy split files between install files and game data files. This was already the case for the Linux version of ET but this wasn't done for the Windows version.

Thus, game data are now stored:
* in `%%userprofile%%\Documents\ETLegacy` (Windows)
* in `$HOME/.etlegacy` (Linux and Mac OS X)

**Note:** do **not** use the same *fs_homepath* for both vanilla ET and ET: Legacy.

This split structure on Windows ensure:
* an easier way to remove unwanted pk3 files that have been downloaded on random servers
* a more robust way to run listen servers
* administrator privileges are no longer required to launch the game, as the `Program Files` directory doesn't need to be written in.

## Basepath - fs_basepath

Defaults on:
* Windows 32-bit: `C:\Program Files\Enemy Territory - Legacy`
* Windows 64-bit: `C:\Program Files (x86)\Enemy Territory - Legacy`
* Linux: `@$HOME/etlegacy` (official binaries install path, distribution packages should use the default `/usr/lib/etlegacy` path)
* Mac OS X: `/Applications/ET Legacy/` containing `ETL.app`

**Important note:** The install path of mods is **fs_basepath**. If you want to install [[third party mods|Compatible Mods]] on your server, put the installation files of the mod into *fs_basepath* similarly to the path structure of the Legacy mod path.

### fs_basepath content

Windows and Linux:

* etmain/
  * campaigncycle.cfg
  * etl_server.cfg (server/engine cfg file)
  * legacy.cfg (mod config file)
  * lmscycle.cfg
  * mapvotecycle.cfg
  * objectivecycle.cfg
  * etkey (file containing your unique GUID)
  * pak0.pk3 (vanilla ET assets)
  * pak1.pk3 (vanilla ET assets)
  * pak2.pk3 (vanilla ET assets)
* legacy/
  * etl_bin\<version>.pk3 (Legacy mod binary pack)
  * pak3\<version>.pk3 (Legacy mod asset pack)
  * qagame.mp.i386.so/dll (Legacy game binary)
  * omni-bot/ (optional)
    * omnibot-et.so/dll (Omni-bot lib)
    * et/ 
      * global_scripts/
* <INSTALLED_MODS>/
  * <INSTALLED_MODS_FILES>
* COPYING.txt
* etl.exe/etl
* etl_bot.sh
* etlded.exe/etlded
* etlded_bot.sh
* etlegacy-x86_64.sh
* INSTALL.txt
* librenderer_opengl1_x86_64
* librenderer_opengl2_x86_64

Mac OS X:

* ETL.app (client)
* etlded (dedicated server)
* etmain/
  * pak0.pk3 (vanilla ET assets)
  * pak1.pk3 (vanilla ET assets)
  * pak2.pk3 (vanilla ET assets)
  * video/etintro.roq (optional)
* legacy/
  * qagame_mac
  * etl_bin_\<version>.pk3
  * pak3_\<version>.pk3
* <INSTALLED_MODS>
  * <INSTALLED_MODS_FILES>

## Homepath - fs_homepath

Contains all downloaded pk3, log, config and extracted binary files.

Defaults on
* `%userprofile%\Documents\ETLegacy\` (WIndows)
* `$HOME/.etlegacy` (Linux)
* `~/Library/Application Support/etlegacy` (Mac OS X)

### fs_homepath content

* <omnibot_MAP.log>
* etmain
  * profile/ (profile path used for etmain)
  * etkey (file containing your unique GUID)
  * <DOWNLOADED_MAPS> (new since 2.77: maps recognized by whitelist)
** *<SERVER_CONTAINER_IP>/<DOWNLOADED_PK3s>* (new since 2.77: custom pk3s not recognized by whitelist)
* legacy
  * cgame.mp.i386.so/dll (ET Legacy cgame binary, also content of `etl_bin\<version>.pk3` extracted after mod start)
  * ui.mp.i386.so/dll (ET Legacy ui binary - also content of `etl_bin\<version>.pk3` extracted after game start)
  * profile/ (profile path used for legacy mod)
  * demos/
  * screenshots/
  * <SERVER_CONTAINER_IP>/<DOWNLOADED_MOD_PK3S> (new since 2.77: mod pk3s not recognized by whitelist)
  * crashlog.txt
  * etlconfig.cfg
  * <DOWNLOADED_MOD_PK3S> (new since 2.77: mod pk3s recognized by whitelist)
...
* *<DOWNLOADED_MOD_PATHES>* (other mods)

## Custom maps and pk3s on servers

* Custom maps, rotation config and campaign pk3 files should always be copied into the etmain folder of *fs_homepath* to ensure the files can be read by all mods. If you put maps into mod folders, users would have to download maps for each mod. 
* Copy all other custom pk3s (sound, skin or whatever packs) into the mod folders. Many pk3s are mod related so better not to put these into `etmain`.