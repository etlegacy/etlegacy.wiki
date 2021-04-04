This page used for tracking [libraries versions](https://github.com/etlegacy/etlegacy-libs) used for the official static version.

*  ✔ - indicates up to date status
*  ⚠ - indicates update required status
*  ❌ - indicates blocked status

The libraries are either stored in the [externally](https://github.com/etlegacy/etlegacy-libs/) in a separate repository, or [internally](https://github.com/etlegacy/etlegacy/tree/master/src) next to the main source code depending on the availability of these libs.

|Library   |Component   |Location   |Version   |Status   |Notes   |Link   |
|:-:|:-:|:-:|:-:|:-:|:-:|---|
|cURL	        |Engine	|External	|7.68.0	 |❌(msvc)|adjust [1](https://github.com/etlegacy/etlegacy-libs/commit/aec78b159aa16a8162001e8331efaec808a2e807)	|https://curl.haxx.se/
|OpenSSL	|Engine	|External (Optional)	|1.1.1g	 |⚠|adjust [1](https://github.com/etlegacy/etlegacy-libs/commit/37e6c5eba94a54782177d4fd5911969bb2e63e73)	|https://www.openssl.org/
|FreeType2	|Engine	|External	|2.10.2	 |⚠|adjust [1](https://github.com/etlegacy/etlegacy-libs/commit/36ae3e5fec80cdc238586d11253c3c5064285b59)	|https://www.freetype.org/
|GLEW	        |Engine	|External	|2.1.0		|✔||http://glew.sourceforge.net/
|SDL2	        |Engine	|External	|2.0.12		|⚠||https://www.libsdl.org/
|ZLib	        |Engine	|External	|1.2.11		|✔||http://www.zlib.net/
|minizip	|Engine	|External	|1.1		|✔||http://www.zlib.net/
|libjpeg-turbo	|Engine	|External	|2.0.4	 |⚠|adjust [1](https://github.com/etlegacy/etlegacy-libs/commit/d556a992d658803acccb69837ce3ced8f17a2e0b)|http://libjpeg-turbo.virtualgl.org/
|libpng	        |Engine	|External	|1.6.37		|✔||http://www.libpng.org/pub/png/libpng.html
|libogg	        |Engine	|External	|1.3.4		|✔||http://www.xiph.org/downloads/
|libvorbis	|Engine	|External	|1.3.6		|⚠||http://www.xiph.org/downloads/
|libtheora	|Engine	|External	|1.1.1		|✔||http://www.xiph.org/downloads/
|OpenAL	        |Engine	|External	|1.19.1		|❌(mingw)||https://github.com/kcat/openal-soft
|SQLite	        |Engine	|External	|3.32.1		|⚠||https://www.sqlite.org/download.html
|tinygettext	|Engine	|Internal	|git [commit 44f906a](https://github.com/tinygettext/tinygettext/commit/44f906a2a01a7246de66b5b94c65d48cc6bacf3e)|⚠|adjust [1](https://github.com/etlegacy/etlegacy/commit/e7ab8d1f7ab65b30e2a99f3839589eed78073cd6) [2](https://github.com/etlegacy/etlegacy/commit/7a2ab7fdc5519a10cb04e74a04e9ee975009b024) [3](https://github.com/etlegacy/etlegacy/commit/011cd14841de86bdc4d041cdb5f61cb1b0ef02ba) [4](https://github.com/etlegacy/etlegacy/commit/54a4c7d8c85fb0502c1675ccc3af5cdacac6e8a9) [5](https://github.com/etlegacy/etlegacy/commit/bb72b87858e5d1891ccc782de14374a2a4ac78d6)	|https://github.com/tinygettext/tinygettext
|Lua	        |Mod	|External	|5.4.3	 |✔|adjust [1](https://github.com/etlegacy/etlegacy-libs/commit/2b774f0193c979fb699448c70b398cb8a6c5e93f)	|https://www.lua.org/
|LuaSQL	        |Mod	|Internal	|2.5.0	 |⚠|adjust [1](https://github.com/etlegacy/etlegacy/commit/1bfae65b93c0ba4879da7a6558372f32660299c5)	|https://github.com/keplerproject/luasql
|Omni-bot	|Mod	|External	|0.86	 |✔|adjust [1](https://github.com/etlegacy/etlegacy/commit/6fe16c61a8af521734b0e781deeb2f504bf0e710)	|https://mygamingtalk.com/forums/forum/82-omnibot-development-and-discussion/ https://github.com/jswigart/omni-bot (stable) https://app.assembla.com/spaces/omnibot
|WolfAdmin	|Mod	|External	|1.2.1	 |✔|rebase etlegacy fork (Legacy branch)	|https://github.com/timosmit/wolfadmin https://github.com/etlegacy/wolfadmin