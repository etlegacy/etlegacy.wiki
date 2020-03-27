This page describes the compatibility of third party mods with ET: Legacy client (`etl` and `etl.exe`) and server (`etlded` and `etlded.exe`).

## Overview

| Mod | Windows | Linux 32 bit | Linux 64 bit | Mac OS X | Raspberry Pi |
|---|---|---|---|---|---|
| Legacy | ✅ | ✅ | ✅ | ✅(10.9-10.14)<br/>❌10.15 | ✅ |
| ETPro  | ❌(client)<br/>✅(server) | ❌(client)<br/>✅(server) | ❌ | ❓(10.9-10.14)<br/>❌10.15+ | ❌ |
| ETrun | ✅ | ✅ | ✅ | ✅(10.9-10.14)<br/>❌10.15 | ❌ |
| Others | ✅ | ✅ | ❌ | ❓(10.9-10.14)<br/>❌10.15+ | ❌ |
| TC: Elite | ✅(client)<br/>❌(server) | ✅(client)<br/>❌(server) | ❌ | ❓(10.9-10.14)<br/>❌10.15+ | ❌ |
| TC: CQB | ✅(client)<br/>❌(server) | ✅(client)<br/>❌(server) | ❌ | ❌ | ❌ |

* **Legacy** is the default mod shipped with ET: Legacy.
* **Others** include ETPub, Jaymod, NoQuarter, Silent, N!tmod, TJMod, ETNam.

## Notes

### General

* Punkbuster enabled servers are not compatible. Read more [[here|FAQ#what-about-compatibility]].
* ETPro does not work with the ET: Legacy client. ETPro servers without PunkBuster start fine. Read more [[here|FAQ#what-about-compatibility]].
* True Combat: Elite and True Combat: CQB need server patches. Read more at [etlmodexep](https://github.com/illwieckz/etlmodexep) and [pimi](https://github.com/illwieckz/pimi) projects.

### Linux

* The Linux 64-bit version of ET: Legacy is only compatible with Legacy mod and ETrun.

### Mac OS X

* Mac OS X 10.8 and older are not compatible.
* On Mac OS X 10.9 to 10.14, only Legacy mod is fully compatible. Other mods might or might not work. Mac OS X 10.14+ seems especially problematic with other mods.
* Starting with Mac OS X 10.15, only 64 bit mod are compatible.
* There is no Omni-bot available for Mac OS X. You will not be able to spawn bots.

### Raspberry Pi

* Compatible platforms are RPi 3B+, RPi 4B.