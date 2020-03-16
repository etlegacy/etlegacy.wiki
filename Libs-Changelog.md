This page used for tracking [libraries versions](https://github.com/etlegacy/etlegacy-libs) used for the official static version.

*  ✅ - indicates up to date status
*  ⚠ - indicates update required status
*  ❌ - indicates blocked status

The libraries are either stored in the [externally](https://github.com/etlegacy/etlegacy-libs/) in a separate repository, or [internally](https://github.com/etlegacy/etlegacy/tree/master/src) next to the main source code depending on the availability of these libs.

|Library   |Component   |Location   |Version   |Status   |Notes   |Link   |
|:-:|:-:|:-:|:-:|:-:|:-:|---|
|cURL	        |Engine	|External	|7.67.0	 |⚠|adjust [1](https://github.com/etlegacy/etlegacy-libs/commit/8bf01e095631824cdd6fa2d59edebf87655c5ab8)	|https://curl.haxx.se/
|OpenSSL	|Engine	|External (Optional)	|1.1.1d	 |✅|adjust in cmake [1](https://github.com/etlegacy/etlegacy-libs/commit/265f19cdaf352efda95e3acb331e2dbeb7ee30bb)	|https://www.openssl.org/
|FreeType2	|Engine	|External	|2.10.1	 |✅|adjust [1](https://github.com/etlegacy/etlegacy-libs/commit/36ae3e5fec80cdc238586d11253c3c5064285b59)	|https://www.freetype.org/
|GLEW	        |Engine	|External	|2.1.0		|✅||http://glew.sourceforge.net/
|SDL2	        |Engine	|External	|2.0.12		|✅||https://www.libsdl.org/
|ZLib	        |Engine	|External	|1.2.11		|✅||http://www.zlib.net/
|minizip	|Engine	|External	|1.1		|✅||http://www.zlib.net/
|libjpeg-turbo	|Engine	|External	|2.0.3	 |⚠|adjust [1](https://github.com/etlegacy/etlegacy-libs/blob/3c0bd98046a25bbc304ae045bd439b974ca5dfd2/jpegturbo/jconfig.h.cmake) [2](https://github.com/etlegacy/etlegacy-libs/blob/3c0bd98046a25bbc304ae045bd439b974ca5dfd2/jpegturbo/jconfigint.h.cmake)	|http://libjpeg-turbo.virtualgl.org/
|libpng	        |Engine	|External	|1.6.37		|✅||http://www.libpng.org/pub/png/libpng.html
|libogg	        |Engine	|External	|1.3.4		|✅||http://www.xiph.org/downloads/
|libvorbis	|Engine	|External	|1.3.6		|✅||http://www.xiph.org/downloads/
|libtheora	|Engine	|External	|1.1.1		|✅||http://www.xiph.org/downloads/
|OpenAL	        |Engine	|External	|1.19.1		|❌||https://github.com/kcat/openal-soft
|SQLite	        |Engine	|External	|3.30.1		|⚠||https://www.sqlite.org/download.html
|tinygettext	|Engine	|Internal	|git [commit 44f906a](https://github.com/tinygettext/tinygettext/commit/44f906a2a01a7246de66b5b94c65d48cc6bacf3e)|✅|adjust [1](https://github.com/etlegacy/etlegacy/commit/e7ab8d1f7ab65b30e2a99f3839589eed78073cd6) [2](https://github.com/etlegacy/etlegacy/commit/7a2ab7fdc5519a10cb04e74a04e9ee975009b024) [3](https://github.com/etlegacy/etlegacy/commit/011cd14841de86bdc4d041cdb5f61cb1b0ef02ba) [4](https://github.com/etlegacy/etlegacy/commit/54a4c7d8c85fb0502c1675ccc3af5cdacac6e8a9) [5](https://github.com/etlegacy/etlegacy/commit/bb72b87858e5d1891ccc782de14374a2a4ac78d6)	|https://github.com/tinygettext/tinygettext
|Lua	        |Mod	|External	|5.3.5	 |✅|adjust [1](https://github.com/etlegacy/etlegacy-libs/commit/383a45f3f8af8d574e4c68b295ace3472f1b05b1)	|https://www.lua.org/
|LuaSQL	        |Mod	|Internal	|2.5.0	 |✅|adjust [1](https://github.com/etlegacy/etlegacy/commit/1bfae65b93c0ba4879da7a6558372f32660299c5)	|https://github.com/keplerproject/luasql
|Omni-bot	|Mod	|External	|0.86	 |✅|adjust [1](https://github.com/etlegacy/etlegacy/commit/6fe16c61a8af521734b0e781deeb2f504bf0e710)	|http://omni-bot.invisionzone.com/ https://github.com/jswigart/omni-bot (stable) https://app.assembla.com/spaces/omnibot
|WolfAdmin	|Mod	|External	|1.2.1	 |⚠|rebase etlegacy fork (Legacy branch)	|https://github.com/timosmit/wolfadmin https://github.com/etlegacy/wolfadmin