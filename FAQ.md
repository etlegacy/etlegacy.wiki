* [General questions](#general-questions)
* [Installation](#installation)
* [Troubleshooting](#troubleshooting)

## General questions

### What is ET: Legacy?

ET: Legacy is based on the source code of Wolfenstein: Enemy Territory which was released under the GPLv3 license. The main goal of this project is to fix bugs, remove old dependencies and make it playable on all major operating systems while still remaining compatible with the ET 2.60b version and as many of its mods as possible. [[Read more|About]].

Note, however, that:
* ET: Legacy is **not compatible** with PunkBuster enabled servers
* ET: Legacy clients **cannot connect** to servers running the ETPro mod

### Is ET: Legacy backwards compatible with 2.60b servers?

That is the purpose of this project!

### Is ET: Legacy compatible with PunkBuster™?

No, unfortunately not. Before the GPL release the PunkBuster code parts of Enemy Territory have been removed from the sources of the GPL release so ET: Legacy does not and never will work on servers where PunkBuster is enabled. But we have one bonus side effect: There is no system wide always running service installed.

### Why does the ETPro mod not work for clients?

ETPro tries to hook itself to some unknown memory region of original ET, preventing the use of any more modern and feature-rich client.

### Will ET: Legacy ever fully support ETPro?

We can't. ETPro anti cheat doesn't allow other binaries than 2.60(b) clients. It is unlikely that ETPro source code will ever be released and without it we would have to add some very complex hacks to make it work. But only the client is affected - on the server side ETPro starts with ET: Legacy server binaries (without PunkBuster).

Also, the [[mod|About]] provided with ET: Legacy aims to be a viable and up-to-date alternative to ETPro. Give it a try!

### How does Legacy mod compare to ET Pro?

The [[mod|About]] provided with ET: Legacy aims to be a viable and up-to-date alternative to ETPro. It isn't a 1:1 copy, but does integrate all useful features for competitive games.

Compared to ETPro, it currently lacks the following:
* ETTV support: as we don't have the source, it is unlikely we'll be able to correctly reverse engineer ETPro to make ET: Legacy compatible with ETPro's ETTV, but we're working on a similar "ETLTV" feature.
* Anti-Cheat: the open source nature of ET: Legacy makes it hard to implement a traditional anti-cheat (which can be bypassed anyway). We're working on a complete authentication system instead that will help to keep the servers clean.

### Are there any good reasons to run ET: Legacy on dedicated ET servers?

There are! The genuine ET engine code for 2.60b hasn't been touched by any developer for more than 6 years. That is quite a long time for a piece of software. ET: Legacy fixed all known security issues and exploits which have been detected since creation of ET 2.60b:
* DDoS protection
* wwwDL exploit
* [CVE-2006-2082](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2006-2082)
* [CVE-2006-3324](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2006-3324)
* [CVE-2006-3325](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2006-3325)
* [CVE-2011-1412](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2011-1412)
* [CVE-2012-3345](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2012-3345)
* [Secunia Advisory SA19984](https://packetstormsecurity.com/files/46066/Secunia-Security-Advisory-19984.html)

You can find all changes in our [[Changelog]]. If you are aware of a security related bug, don't hesitate to let us know about the issue!

### Does ET: Legacy dedicated server allow 2.55 clients to join?

No. It  will never support 2.55 clients because:
* we can't do support or find issues of unknown code. 2.55 code is not available
* not all mods support 2.55 but vice versa
* having different client implementations connected on same server will have side effects and is finally not fair. Many bugs/exploits have been fixed with 2.60 code
* 2.60 has some brilliant new features which can't be used if 2.55 clients are connected
* 2.55 clients are insecure and no one should use them anymore! It is just like running Win 95 and connecting to the internet :O

### Why is this project not available in Steam? This would surely revive this game!

While the engine and game source code have been released under a free and open source license, the original assets (3D models, textures, sounds, etc.) were not. ET: Legacy still uses the original, proprietary assets, and we're legally unable to put it on Steam without replacing all the assets with our original work first. The required workload to make this happens is quite huge (see #218), but feel free to contribute if you want to see this happening one day.

### When will the next ET:Legacy version be released?

There is no ETA and it will be released when it is ready. You can however help make it happen sooner by becoming involved in the project.
Check the [current milestone](https://github.com/etlegacy/etlegacy/issues) to get an overview of what needs to be done before the next release.

## Installation

> It is essential that you read our [INSTALL.txt](https://raw.githubusercontent.com/etlegacy/etlegacy/master/docs/INSTALL.txt) file that is shipped with the latest binaries.

### Can I overwrite my previous Wolfenstein: Enemy Territory installation?

**No**. Don't try to overwrite an existing Wolfenstein: Enemy Territory installation. Choose a different folder! Also, don't try to overwrite a previous ET: Legacy version. Uninstall it first!

### Can I install ET: Legacy alongside the original Wolfenstein: Enemy Territory installation?

Yes! You can install both as if they were separate games.

### ET: Legacy does not start. What do I do?

In order to run ET: Legacy you'll **need to copy assets** from an original Wolfenstein: Enemy Territory installation.

Our installer do it for you, but you can also manually download them legally and for free from the [official Splash Damage website](http://www.splashdamage.com/content/download-wolfenstein-enemy-territory).

Make sure the following genuine ET files are located in the `etmain` folder of [[fs_homepath|Path and File Structure]]:

* pak0.pk3
* pak1.pk3
* pak2.pk3

### Can I use my ET config files for ET: Legacy?

**No**. This is likely to produce unwanted side effects, as many cvars have been deleted, changed or added. See [[List of Cvars]]. We have constantly removed unused cvars from the code and because any cvar from your config file is processed at runtime the game does not benefit if you use config files containing more cvars definitions than required. Literally  hundreds of cvars have been removed from genuine GPL code while we have added a few.

### On Windows, the game complains about some missing Visual C++ Redistributable file. What do I do?

Make sure to have the [Microsoft Visual C++ 2013 Redistributable Package (x86)](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads) installed.

The Windows installer will propose you to install it if it is not detected on your machine.

### On Mac OS X, ET: Legacy only works with Legacy mod. What do I do?

The Legacy mod is the only compatible mod with Mac OS X version. Other mods will most probably not work unless they provide an updated version. See [[Compatible Mods]].

Also, the binaries are only compatible with Mountain Lion (10.8) or better.

### On Linux 64 bit, the ET: Legacy 64 bit version can only connect to servers running Legacy mod. What do I do?

Linux 64 bit ET: Legacy clients can only connect to servers running mods providing a 64 bit version.
At the moment, only the Legacy mod is available in 64 bit version, while all other existing mods are available in 32 bit only version.

If you want to **be able to play 32 bit-only mods**, you should **install the Linux 32 bit version**. Don't forget to install the required 32 bit libraries on your 64 bit machine.

### ET: Legacy can only connect to servers not running PunkBuster. What do I do?

ET: Legacy **does not and never will work** on servers where PunkBuster is running. This is because the PunkBuster code  has been removed from the sources prior of the GPL source code release by IdSoftware. PunkBuster is now unsupported by EvenBalance and thus useless anyway. 

### How do I minimize and maximize the ET: Legacy client?

Simply press ALT + TAB. It is much faster than genuine ET.

### How can I try the new openGL 3.2 renderer?

Launch the ET: Legacy client with the *+set cl_renderer opengl2* parameter. Note this is still work in progress.

Use *+set cl_renderer opengl1* to revert back to the old renderer.

### How can I enable the surround sound?

In the `Settings > System` menu, ensure the `Sound Control System` audio option is set to `OpenAL` (default is `SDL2`).

### How can I change default fonts?

Put your new fonts in the `etmain/fonts` (or `legacy/fonts`) folder. Ensure to rename them **ariblk.ttf** and **courbd.ttf**.

### How to set up a custom game resolution?

The cvar `r_mode -1` enables custom values. We do recommend to use the real desktop resolution which is `r_mode -2`.

To set custom resolutions open your console and enter:

```
/r_mode -1
/r_customheight 1600
/r_customwidth 900
/vid_restart
```

### My FPS are poor compared to vanilla ET. What do I do? How to increase FPS?

By default ET: Legacy sets the game resolution to the used OS desktop resolution. This wasn't the default behaviour of vanilla ET and the resolution set by ET: Legacy might be higher compared to vanilla ET especially when widescreen devices are plugged in. But higher resolutions require more calculations and as result FPS may not be satisfactory anymore.
* If you want to compare FPS (ET vs. ET: Legacy), choose the same resolution as used in vanilla ET.
* If you want to increase FPS in general, lower the game resolution but keep your aspect ratio.

## Troubleshooting

### General issues

#### ERROR: Connection aborted - corrupt/duplicate official pak file server installation

This is a server side issue and clients can't fix it. In most cases there are duplicate .pk3 files in `fs_homepath` *and* `fs_basepath` on the server. Admins should remove the files from `fs_homepath`. See [[Path and File Structure]].

#### Unknown Event: 129

When you have a dll of a mod in `fs_homepath` and you connect to a server the very first time, this dll in `fs_homepath` is used instead of the server dll, causing different events from that server. Remove the file in `fs_homepath`.

#### Axis players hear allied sound announcements and vice versa

Same reason as for the **Unknown Event** issue.

#### ERROR: BG_IndexForString: unknown token 'Tripmine’

This means you do not have `pak3.pk3` in your path or the legacy client mod file (cgame) is not loaded.

#### ERROR: VM_Create on UI failed

Make sure you installed your game correctly and that the proper [[path and file structure]] is preserved.

#### Mouse movement is too slow/fast! I cannot aim!

Go to the `Options` menu and adjust your `Mouse sensitivity`. It is different from ET 2.60b.

### Linux issues

#### I have extremely low FPS on my AMD Radeon graphics card

Try using `r_primitives 2`. Don't forget to restart the renderer with `vid_restart`.

#### No sound - audio driver not found

If you get the following, ensure you have PulseAudio installed.

```
SDL audio driver is "(UNKNOWN)"
SDL_OpenAudio() failed: No available audio device
```

Don't forget that you might need to have 32 bit sound libraries installed as well (f.e. libasound).

#### Tilde key (~) does not open my console!

Use `SHIFT + Esc` key combination. This should work on any keyboard layout!

#### Client crashes directly on startup

SDL might not detect a valid graphical mode automatically. Start ET: Legacy with:

```
./etl +set r_fullscreen 1 +set r_mode <MODE_NUMBER>
```

Replace `<MODE_NUMBER>` with the right resolution integer from `r_mode` but don't use `r_mode -2`. See [[List of Cvars]].

#### I can't connect to True Combat: Elite servers on linux

You are probably missing `libstdc 5`.

### Anticheats compatibility

#### silEnT

Newer silEnT mod whitelists official ET: Legacy releases. If you connect to a silEnT mod server with a client compiled from source, then the admins may tell you that they get a lot of warnings about your client.

#### Nitmod (NxAC)

NxAC Client Cvars Scanner searches for some cvars which were unused or obsolete and therefore removed from ET: Legacy.

If you get errors such as the following, you might have to create a dummy cvar, f.e. `seta r_nv_fogdist_mode "GL_EYE_RADIAL_NV"`.

```
NxAC: CVAR_VIOLATION
Cvar: r_nv_fogdist_mode INCLUDE NV ()
```

Although we do keep several dummy cvars in the source code to remain compatible with W:ET 2.60b, in this particular case a better solution would be to contact the server admins or N!tmod authors and tell them their anticheat is badly configured.