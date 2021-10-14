This page used for tracking [libraries versions](https://github.com/etlegacy/etlegacy-libs) used for the official static version.

**Location**
* Internal - in [etlegacy](https://github.com/etlegacy/etlegacy) repo
* External - in [etlegacy-libs](https://github.com/etlegacy/etlegacy-libs) repo or directly downloaded
* Third party - in another repo

**Status**
*  ✔ - up to date
*  ⚠ - update required
*  ❌ - blocked

**Notes**
* Changes required for integration

The libraries are either stored in the [externally](https://github.com/etlegacy/etlegacy-libs/) in a separate repository, or [internally](https://github.com/etlegacy/etlegacy/tree/master/src) next to the main source code depending on the availability of these libs.

|Library   |Component   |Location   |Version   |Status   |Notes   |Link   |
|:-:|:-:|:-:|:-:|:-:|:-:|---|
|cURL	        |Engine	|External	|7.79.1	 |✔|downloaded|https://curl.haxx.se/
|WolfSSL	|Engine	|External 	|4.8.1	 |✔|downloaded + local patch|https://www.wolfssl.com/
|OpenSSL	|Engine	|External 	|1.1.1l	 |✔|downloaded|https://www.openssl.org/
|FreeType2	|Engine	|External	|2.10.2	 |⚠|adjust [1](https://github.com/etlegacy/etlegacy-libs/commit/36ae3e5fec80cdc238586d11253c3c5064285b59)	|https://www.freetype.org/
|GLEW	        |Engine	|External	|2.1.0		|✔||http://glew.sourceforge.net/
|SDL2	        |Engine	|External	|2.0.16 & 2.0.14		|✔ & ❌([win32](https://github.com/etlegacy/etlegacy-libs/commit/ce9ea73ef3bd5a93368cb35123c1671fb5e5cdbe))|downloaded + See [#1682](https://github.com/etlegacy/etlegacy/issues/1682) for 2.0.18|https://www.libsdl.org/
|ZLib	        |Engine	|External	|1.2.11		|✔||http://www.zlib.net/
|minizip	|Engine	|External	|1.1		|✔||http://www.zlib.net/
|libjpeg-turbo	|Engine	|External	|2.0.4	 |⚠|adjust [1](https://github.com/etlegacy/etlegacy-libs/commit/d556a992d658803acccb69837ce3ced8f17a2e0b)|http://libjpeg-turbo.virtualgl.org/
|libpng	        |Engine	|External	|1.6.37		|✔||http://www.libpng.org/pub/png/libpng.html
|libogg	        |Engine	|External	|1.3.5		|✔||http://www.xiph.org/downloads/
|libvorbis	|Engine	|External	|1.3.7		|✔||http://www.xiph.org/downloads/
|libtheora	|Engine	|External	|1.1.1		|✔||http://www.xiph.org/downloads/
|OpenAL	        |Engine	|External	|1.19.1		|❌(mingw)||https://github.com/kcat/openal-soft
|SQLite	        |Engine	|External	|3.36.1		|✔||https://www.sqlite.org/download.html
|tinygettext	|Engine	|Internal	|[commit 51d1adc](https://github.com/tinygettext/tinygettext/commit/51d1adc139568ca8bb50a9eecaf62ac0fbfa9803)|✔|adjust for pre-C++17, C++11 compatibility|https://github.com/tinygettext/tinygettext
|Lua	        |Mod	|External	|5.4.3	 |✔|adjust [1](https://github.com/etlegacy/etlegacy-libs/commit/2b774f0193c979fb699448c70b398cb8a6c5e93f)	|https://www.lua.org/
|LuaSQL	        |Mod	|Internal	|2.6.0	 |✔|adjust [1](https://github.com/etlegacy/etlegacy/commit/1bfae65b93c0ba4879da7a6558372f32660299c5)	|https://github.com/keplerproject/luasql
|Omni-bot	|Mod	|Third party	|0.87	 |✔|adjust [1](https://github.com/etlegacy/etlegacy/commit/6fe16c61a8af521734b0e781deeb2f504bf0e710)	|https://mygamingtalk.com/forums/forum/82-omnibot-development-and-discussion/ https://github.com/jswigart/omni-bot (stable) https://app.assembla.com/spaces/omnibot
|WolfAdmin	|Mod	|Third party	|1.2.1	 |✔|rebase etlegacy fork (Legacy branch)	|https://github.com/timosmit/wolfadmin https://github.com/etlegacy/wolfadmin