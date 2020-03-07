## General questions

### What is ET: Legacy?

ET: Legacy is based on the source code of Wolfenstein: Enemy Territory which was released under the GPLv3 license. The main goal of this project is to fix bugs, remove old dependencies and make it playable on all major operating systems while still remaining compatible with the ET 2.60b version and as many of its mods as possible. [[Read more|About]].

Note, however, that:
* ET: Legacy is **not compatible** with PunkBuster enabled servers
* ET: Legacy clients **cannot connect** to servers running the ETPro mod

### Is ET: Legacy backwards compatible with 2.60b servers?

That is the purpose of this project!

### Is ET: Legacy compatible with PunkBuster™?

No, unfortunately not. Before the GPL release the PunkBuster™ code parts of Enemy Territory have been removed from the sources of the GPL release so ET: Legacy does not and never will work on servers where PunkBuster™ is enabled. But we have one bonus side effect: There is no system wide always running service installed.

### Why does the ETPro mod not work for clients?

ETPro tries to hook itself to some unknown memory region of original ET, preventing the use of any more modern and feature-rich client.

### Will ET: Legacy ever fully support ETPro?

We can't. ETPro anti cheat doesn't allow other binaries than 2.60(b) clients. It is unlikely that ETPro source code will ever be released and without it we would have to add some very complex hacks to make it work. But only the client is affected - on the server side ETPro starts with ET: Legacy server binaries (w/o PunkBuster™).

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
* 2.60 has some brilliant new features which can’t be used if 2.55 clients are connected
* 2.55 clients are insecure and no one should use them anymore! It is just like running Win 95 and connecting to the internet :O

### Why is this project not available in Steam? This would surely revive this game!

While the engine and game source code have been released under a free and open source license, the original assets (3D models, textures, sounds, etc.) were not. ET: Legacy still uses the original, proprietary assets, and we're legally unable to put it on Steam without replacing all the assets with our original work first. The required workload to make this happens is quite huge (see #218), but feel free to contribute if you want to see this happening one day.

### When will the next ET:Legacy version be released?

There is no ETA and it will be released when it is ready. You can however help make it happen sooner by becoming involved in the project.
Check the [current milestone](https://github.com/etlegacy/etlegacy/issues) to get an overview of what needs to be done before the next release.

## Installing and running ET: Legacy

## Troubleshooting