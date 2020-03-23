The updated ET: Legacy client and server come with a lot of improved and new functionalities. This page provides an outline of the changes and improvements present in ET: Legacy, as well as (links to) configuration items that you may use.

## General information

ET: Legacy has new, additional or changed [[cvars|List of Cvars]] and slightly different [[Path and File Structure]]. 

Please check the associated pages for more information.

## Engine

#### SQLite3

There is a SQLite3 database management system built in.

Cvars:
* db_status
* db_url

### Client engine

#### Built-in minimizer

Simply press `ALT + TAB` to minimize or maximize the game. This is much faster than Wolfenstein: Enemy Territory.

#### New openGL 3.2 renderer

To try the new renderer, launch the client with the `+set cl_renderer opengl2` parameter. Note this is still work in progress!

Use `+set cl_renderer opengl1` to revert back to the original renderer.

#### Surround sound

To enable surround sound, in the `Settings > System` menu, ensure the `Sound Control System` audio option is set to `OpenAL` (default is `SDL2`).

#### Default fonts

To change the default fonts, put your new fonts in the `etmain/fonts` (or `legacy/fonts`) folder. Ensure to rename them **ariblk.ttf** and **courbd.ttf**.

#### Custom game resolution

The cvar `r_mode -1` enables custom values. It is recommended to use the real desktop resolution with `r_mode -2`.

To set a custom resolution, open your console and enter:

```
/r_mode -1
/r_customheight 1600
/r_customwidth 900
/vid_restart
```

### Server Engine

#### Heartbeat and tracking

Cvars:
* dedicated
* sv_advert

#### Logging and security

Cvars:
* logfiles
* sv_protect
* sv_protectLog

#### Server side demo recording

Commands:
* demo_record
* demo_play
* demo_stop

#### Wallhack prediction

Cvars:
* sv_wh_active
* sv_wh_bbox_horz
* sv_wh_bbox_vert
* sv_wh_add_xy
* sv_wh_check_fov

> The default values of the anti-wallhack bounding box (60/100) are considerably larger than the normal player bounding box values of 36 and 72 used by ET. The reason for this is that it is better to predict a player as visible when he is not than the contrary. This may give a slight advantage to wallhackers, but this should not be significant. If you change these cvars, pay attention: if set to smaller values, players may not become immediately visible when players go around corners.