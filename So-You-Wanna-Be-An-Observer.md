# So You Wanna Be An Observer
![](https://media.discordapp.net/attachments/323745005585825803/1061694304009072721/a.png)

*A Journeyman's Guide to Competitive Neotokyo Observing in ~~Unnecessary~~ Detail*

## What's New
* **Autorotate default change** _(changed 2025/02/03)_
  * The camera auto-rotate is now enabled by default, and can be explicitly disabled via the cookie.
  * Bugs with the rotate mode and the cookie reading were also fixed.
* **Per-client camera lerp control** _(added 2025/02/03)_
  * The camera lerp cvar has been converted into per-client `spec_lerp_scale` cookie,
    for improved control over the lerp effect.
* **Teleport binds support** _(added 2025/02/02)_
  * Observers may teleport using `sm_spec_pos` binds for preconfigured camera shots.
  * Smoothed transitions are also supported with the `sm_spec_lerpto` binds.
* **Camera orbit** _(added 2025/02/02)_
  * Holding `+thermoptic` whilst in free-fly mode can be used to orbit the camera, similar to the player-follow mode.
* **Vertical camera movement** _(added 2025/02/02)_
  * Support was added for the `+up` and `+down` binds to allow up/down camera motion.
* **Target players by look direction** _(added 2024/01/21)_
  * This may be useful when targeting players from an observer overlay.

## General recommended settings

### Game Video settings
* Set your in-game aspect ratio to your target stream output, probably 16:9.
* Set your in-game resolution to be at least the stream target resolution (probably 1920x1080 or 1280x720), to avoid blurry image.
* For nicer visual quality, set your in-game graphics quality settings high if your PC can reach your stream output target fps (probably 60 fps) comfortably. You don't need 500 fps to spectate. Do note however that high settings might leave you more prone to map-change crashing.

### Game Audio settings
* If you're using surround sound: set your in-game audio output channels to match your stream target, probably 2 channels/stereo. Down-mixing surround sound to stereo can sound weird for the listener.

## OBS troubleshooting
If you have trouble with stream quality or performance:
* [Twitch: Broadcasting Guidelines](https://help.twitch.tv/s/article/broadcasting-guidelines) (YMMV; play around with these to find good values for your connection)
* [OBS: Dropped Frames And General Connection Issues](https://obsproject.com/wiki/Dropped-Frames-and-General-Connection-Issues)

## Server-stored observer preferences
These game server "client cookies" can be used by observers to set a few preferences.

Supported values: 0 and 1. You can set these commands in the game console when connected to a tournament server. These only need to be set once per server; that particular server will then remember them for you.

For maximum convenience, you can set these in your [observer config](#config).

Recommended preferences:

* `sm_cookies spec_autorotate 1` - Automatically rotate the camera to match the look direction of your new spectate target. This eliminates the need to rapidly turn around when switching between players facing different view angles in the map. The lack of constant spinning around makes for (imo) better viewing experience.

* `sm_cookies spec_newround_ghost 1` - Automatically spectate a spawning ghost. This can be nice for presenting the new round's ghost position to viewers, although you'll have to then manually switch away from this camera angle as players spawn in.

## Config
For your own convenience, it's highly recommended to create a custom **observer config**,
separate from your **player config**.

### Config location
The config files go to `Steam\steamapps\common\NEOTOKYO\NeotokyoSource\cfg`, and should be named with the extension `.cfg`.

For example, to activate a config named "observer.cfg", you could type to console: `exec observer`.

### Backing up an existing configuration
If you're using any non-default options/binds for Neotokyo, you probably want to save those as a backup file first.

Open the in-game console, and type `host_writeconfig player` to write your current config into a `player.cfg` file. You can replace "player" with anything you like, for example your player name.

Note that this only works if your configs folder is **not** write-protected. If it is, you'll have to undo the write protection temporarily to be able to write configs in this manner.

Then, you can re-apply the player config with `exec player` (replace "player" with your config name).

To apply your player config automatically on game launch, set `+exec player` to your Neotokyo [advanced launch options](https://help.steampowered.com/en/faqs/view/7D01-D2DD-D75E-2955).

### Example observer config contents

Commented example config sections follow. Reader is encouraged to modify & combine the example contents to their liking. The full example config is also [available here](https://pastebin.com/nGuWLhe8).

For more possible binds, see the [repo main README](https://github.com/Rainyan/sourcemod-nt-spec-quicktarget), or type `sm_binds` to the game console while connected to a tournament server.

For a listing of keybind names for unusual keys/mouse buttons, see [the keys list in VDC wiki](https://developer.valvesoftware.com/wiki/Bind#Special_Keys).


#### Observer specific settings
```
// Set this to your own player name.
// Convenient for getting an observer "clantag"
// without needing to set it manually.
name "[OBS] NeotokyoNoob"

// Un-comment and set to a good value, to have a consistent in-game volume level for your streams.
// Should be somewhere in range 0-1, 1 being full volume.
//volume 0.75

// If you are a flickshot god with 999 sensitivity,
// then you probably want to set something lower
// to avoid making your viewers motion sick.
//sensitivity 1.0

// Hide any debug gadgets from being visible in the stream.
net_graph 0
cl_showpos 0
```

#### Highlighting your spectator target in the overlay
```
// This highlights your current spectated player in the stream health overlay
sm_setobserver
```

#### Essential binds
Don't know the teams, don't know the map, feeling lost observing empty halls while the kill feed of unseen frags ruthlessly keeps growing?
Worry not, for this single bind will make you look like you know what you're doing.
Never miss another frag.

More accurately, this bind will send your camera to newest event from the following:
* Player who did damage
* Player who got a kill
* Player who picked up the ghost
```
///////////////////////
//  ESSENTIAL BINDS  //
///////////////////////

// Ask the observer plugin to send you to a point of interest.
// Very useful if you don't know what exactly is happening,
// but must get the camera to off-screen action ASAP.
bind x "sm_spec_last_event"
```

#### Other useful binds
The usefulness of these will depend on your observing style.
I know some people use the numbered binds extensively, whereas I like to rely more on the "...\_spec\_..." commands myself.

* Target by look direction: hold sprint and press mouse1. Also available as bind command: `sm_spec_latch_to_aim`

```
//////////////////////////
//  OFTEN USEFUL BINDS  //
//////////////////////////

// Start following the player closest to current camera position.
// Useful for instantly latching onto the correct player
// when transitioning away from free-fly mode,
// without needing to cycle through players.
// The latch-style binds should ideally be easily accessible
// from your movement keys finger position, since you want
// to be able to latch smoothly from a moving camera.
bind z "sm_spec_latch_to_closest"

// Spectate the fastest moving player.
// Useful for latching onto a recon rush directly from free-fly mode,
// or if a caster is calling attention to an off-screen rush.
bind f "sm_spec_latch_to_fastest"

// Spectate the player who last got hurt.
// Useful for flipping between duel participants' perspectives.
bind h "sm_spec_last_hurt"

// Bind the number keys to directly observe ten individual players.
// Useful when you know you want to observe a specific player,
// e.g. because a caster is commenting something related to them.
//   - Numbers 1-5 are always Jinrai.
//   - Numbers 6-0 are always NSF.
// Need to observe NSF player in a clutch? Just slap the entire 6-0 keys row!
bind 1 "slot1; sm_spec_slot 1"
bind 2 "slot2; sm_spec_slot 2"
bind 3 "slot3; sm_spec_slot 3"
bind 4 "slot4; sm_spec_slot 4"
bind 5 "slot5; sm_spec_slot 5"
bind 6 "slot6; sm_spec_slot 6"
bind 7 "slot7; sm_spec_slot 7"
bind 8 "slot8; sm_spec_slot 8"
bind 9 "slot9; sm_spec_slot 9"
bind 0 "slot10; sm_spec_slot 10"
```

#### Flexing binds
Pull off one of these and become the coolest observer in the block.

These rely on good ping to the server to actually look nice, so you probably don't want to attempt these intercontinentally.
```
/////////////////////
//  FLEXING BINDS  //
/////////////////////

// Follow a live grenade's path through the air.
bind g "sm_spec_follow_grenade"

// Toggle smoothly lerping between targets.
// Could look cool in the right context,
// although possibly very off-putting if overused.
bind l "sm_spec_toggle_lerp"
```
