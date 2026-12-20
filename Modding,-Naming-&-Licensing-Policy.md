## Derivative Works, Mod Naming, and Licensing Policy

We strongly encourage the community to build upon the **ET: Legacy** codebase to create new gametypes, user interfaces, weapons, and gameplay mechanics. To ensure a clear, consistent, and transparent experience for all players in the server browser, developers creating derivative mods or forks must adhere to the following guidelines regarding naming, versioning, branding, and licensing.

---

### 1. Mod Naming and Versioning Requirements

The official `legacy` mod is dedicated to providing a clean, close-to-vanilla *Wolfenstein: Enemy Territory* experience with quality-of-life improvements. When releasing a modified version of the game code, you must clearly distinguish your project from official releases:

* **Unique Mod Name (`fs_game`):** You must assign a unique mod directory and `fs_game` name to your project. Do not use `legacy` as the mod name for modified builds.
* **Distinct Version Strings:** You must replace the official ET: Legacy version strings with your own project's versioning scheme.


***


**Renaming your ET: Legacy fork**

In the root `CMakeLists.txt`, change these two lines:

```cmake
set(MODNAME "legacy" CACHE STRING "Default mod name")
set(MODURL "www.etlegacy.com" CACHE STRING "Default mod URL")
```

***MODNAME*** is your mod's name. It must not be `legacy`. It sets the mod folder (`fs_game`), the pk3 name, and the `gamename` value that server browsers and the master server show.

***MODURL*** is your project's website. Players see it as the `mod_url` value in server info.

> These values are cached by CMake. Start with a clean build folder, or pass `-DMODNAME=mymod -DMODURL=...` to `cmake`.


***


**If you build with easybuild**

**Linux/macOS (`easybuild.sh`):** the script always passes its own values to CMake, which override `CMakeLists.txt`. Replace `legacy` and `www.etlegacy.com` in these two lines with your mod's name and URL:

```sh
MODNAME=${MODNAME:-legacy}
MODURL=${MODURL:-www.etlegacy.com}
```

**Windows (`easybuild.bat`):** the build uses `CMakeLists.txt`, but the step that copies files to your game folder still uses `legacy`. In the first line, replace `legacy` with your mod's name. In the second line, replace `\legacy\` with `\%modname%\` (the variable you set in the first line), or simply with your mod's name.

```bat
SET modname=legacy
CALL:COPYFROMPATH "%cd%\legacy\" "*.pk3 qagame*.dll *.dat" "!game_basepath!\%modname%\"
```


---

### 2. Branding and Attribution

* **Official Branding:** Do not use the **ET: Legacy** name or official logos to market, title, or represent your derivative mod as an official release.
* **Attribution:** You are encouraged to credit the upstream project using clear, descriptive phrasing such as *"Based on ET: Legacy"* or *"Powered by ET: Legacy"*.

---

### 3. Master Server Listing Policy

To prevent player confusion in the in-game server browser, the official master server enforces strict verification for servers advertising the `legacy` mod:

1. **Official Builds Only:** Only servers running unmodified, official ET: Legacy builds (official releases or development snapshots) are permitted to list under the `legacy` mod name.
2. **Notice and Grace Period:** Server administrators hosting modified builds under the `legacy` mod name will be contacted by the ET: Legacy team to update their mod naming and versioning.
3. **Delisting:** If the naming and versioning conflicts are not resolved within **one (1) month** of receiving notice, the affected servers will be hidden from the master server list until the mod is properly renamed.
4. **Reinstatement:** Once the mod has been updated with a distinct `fs_game` name and version string, the server will be restored to the master list. Our team is available to assist developers and server administrators with this transition upon request.

---

### 4. License Compliance (GNU GPLv3)

**ET: Legacy** is free software licensed under the **GNU General Public License v3.0 (GPLv3)**. 

If you distribute or make available a modified version of ET: Legacy (including client-side binaries, game libraries, or modified `.pk3` game code) to players, you are legally obligated under the terms of the GPLv3 to:

* Make the complete corresponding source code of your modifications publicly available under the same GPLv3 license.
* Retain all original copyright notices and license headers in the source files.

Adhering to these open-source principles ensures that the community remains transparent, collaborative, and accessible to future developers. Servers found to be in violation of the license may be removed from the master server list.