This page used for tracking [libraries versions](https://github.com/etlegacy/etlegacy-libs) used for the latest snapshot version.

**Location**
* Internal - in [etlegacy](https://github.com/etlegacy/etlegacy) repo
* External - in [etlegacy-libs](https://github.com/etlegacy/etlegacy-libs) repo or directly downloaded
* Third party - in another repo

**Status**
*  ✔️ - up to date
*  ⚠️ - update required
*  ❌ - blocked

**Notes**
* Changes required for integration

The libraries are either stored in the [externally](https://github.com/etlegacy/etlegacy-libs/) in a separate repository, or [internally](https://github.com/etlegacy/etlegacy/tree/master/src) next to the main source code depending on the availability of these libs.

|Library   |Component   |Location   |Version   |Status   |Notes   |Link   |
|:-:|:-:|:-:|:-:|:-:|:-:|---|
|cURL	        |Engine	|External	|7.80.0	 |⚠️|downloaded|https://curl.haxx.se/
|WolfSSL	|Engine	|External 	|5.0.0	 |⚠️|downloaded + local patch|https://www.wolfssl.com/
|OpenSSL	|Engine	|External 	|1.1.1l	 |⚠️|downloaded|https://www.openssl.org/
|FreeType2	|Engine	|External	|2.10.2	 |⚠️|adjust [1](https://github.com/etlegacy/etlegacy-libs/commit/36ae3e5fec80cdc238586d11253c3c5064285b59)	|https://www.freetype.org/
|GLEW	        |Engine	|External	|2.3.1		|✔️|adjust [1](https://github.com/etlegacy/etlegacy-libs/pull/28/changes/1b3ed16c82e8382a3413ce67a16bc5411e15d393)|http://glew.sourceforge.net/
|SDL2	        |Engine	|External	|2.0.16 & 2.0.14		|⚠️ & ❌([win32](https://github.com/etlegacy/etlegacy-libs/commit/ce9ea73ef3bd5a93368cb35123c1671fb5e5cdbe))|downloaded + See [#1682](https://github.com/etlegacy/etlegacy/issues/1682) for 2.0.18|https://www.libsdl.org/
|ZLib	        |Engine	|External	|1.3.2		|✔️||http://www.zlib.net/
|minizip	|Engine	|External	|1.3.2		|✔️||http://www.zlib.net/
|libjpeg-turbo	|Engine	|External	|2.0.4	 |⚠️|adjust [1](https://github.com/etlegacy/etlegacy-libs/commit/d556a992d658803acccb69837ce3ced8f17a2e0b)|http://libjpeg-turbo.virtualgl.org/
|libpng	        |Engine	|External	|1.6.39		|✔️||http://www.libpng.org/pub/png/libpng.html
|libogg	        |Engine	|External	|1.3.6		|✔️||http://www.xiph.org/downloads/
|libvorbis	|Engine	|External	|1.3.7		|✔️||http://www.xiph.org/downloads/
|libtheora	|Engine	|External	|1.1.1		|✔️||http://www.xiph.org/downloads/
|OpenAL	        |Engine	|External	|1.19.1		|❌(mingw)||https://github.com/kcat/openal-soft
|SQLite	        |Engine	|External	|3.54.0		|✔️||https://www.sqlite.org/download.html
|Lua	        |Mod	|External	|5.4.9	 |✔️|adjust [1](https://github.com/etlegacy/etlegacy-libs/commit/ee7cee28720f06bf539e4965684b4b65060e8b09)	|https://www.lua.org/
|LuaSQL	        |Mod	|Internal	|2.8.1	 |✔️|adjust [1](https://github.com/etlegacy/etlegacy/pull/3650/changes/e9f97e7c2df476cad28f963599fbb15c41005cf4) [2](https://github.com/etlegacy/etlegacy/pull/3650/changes/a91a73c05c5eb3c41bd16860af2d972af67a349a) |https://github.com/keplerproject/luasql
|Omni-bot	|Mod	|Third party	|0.93	 |✔️|adjust [1](https://github.com/etlegacy/etlegacy/commit/6fe16c61a8af521734b0e781deeb2f504bf0e710)	|https://mygamingtalk.com/forums/forum/82-omnibot-development-and-discussion/ https://github.com/jswigart/omni-bot (stable) https://app.assembla.com/spaces/omnibot
|WolfAdmin	|Mod	|Third party	|1.2.1	 |✔️|rebase etlegacy fork (Legacy branch)	|https://github.com/timosmit/wolfadmin https://github.com/etlegacy/wolfadmin