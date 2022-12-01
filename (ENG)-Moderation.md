Shown commands are related with moderation on server.
### /help
**Usage:** `/help [category]`
<br> **Permission:** `NONE`
<br> Get a brief summary of the commands.

### /motd
**Usage:** `/motd [message]`
<br> **Permission:** `NONE`
<br> Get a server MOTD. If user has `MOTD` permission he can redact MOTD with this command.

### /about
**Usage:** `/about`
<br> **Permission:** `NONE`
<br> Get a brief summary about kakashi.

### /mods
**Usage:** `/mods`
<br> **Permission:** `NONE`
<br> Get a list about moderators on server.

### /ban
**Usage:** `/ban <ipid> <duration> <reason>`
<br> **Permission:** `BAN`
<br> Ban specific player. Ban is given through IP-address and hardware. The duration of the ban is indicated either by the word `perma`, if a permanent ban is needed, or by the time in the format `YYyWWwDDdHHhMMmSSs`, where YY is years, WW is weeks, DD is days, HH is hours, MM is minutes, SS is seconds. For example, `1h30m` is a ban for an hour and a half.

### /unban
**Usage:** `/unban <id>`
<br> **Permission:** `BAN`
<br> Invalidate the ban in the server database.

### /kick
**Usage:** `/kick <ipid> <reason>`
<br> **Permission:** `KICK`
<br> Kick all players, which are sitting from specific IPID.

### /mute
**Usage:** `/mute <uid>`
<br> **Permission:** `MUTE`
<br> Mute player in IC chat.

### /unmute
**Usage:** `/unmute <uid>`
<br> **Permission:** `MUTE`
<br> Unmute player in IC chat. 

### /ooc_mute
<br> **Usage:** `/ooc_mute <uid>`
<br> **Permission:** `MUTE`
<br> Mute player in OOC chat.

### /ooc_unmute
<br> **Usage:** `/ooc_unmute <uid>`
<br> **Permission:** `MUTE`
<br> Unmute players in OOC chat.

### /blockwtce
<br> **Usage:** `/blockwtce <uid>`
<br> **Permission:** `MUTE`
<br> Forbid player to use WTCE buttons.

### /unblockwtce
<br> **Usage:** `/unblockwtce <uid>`
<br> **Permission:** `MUTE`
<br> Allow player to use WTCE buttons.

### /bans
**Usage:** `/bans`
<br> **Permission:** `BAN`
<br> Get a list about 5 recent bans.

### /allowblankposting
<br> **Usage:** `/allowblankposting`
<br> **Permission:** `MODCHAT`
<br> Allow/forbid sending blank messages in area.

### /baninfo
**Usage:** `/baninfo <ban id> OR {ban id|ipid|hdid} {"ban id"|"ipid"|"hdid"}`
<br> **Permission:** `BAN`
<br> Get an infortmation about ban via ID, IPID or HDID.

### /reload
**Usage:** `/reload`
<br> **Permission:** `SUPER`
<br> Apply changes to the main configuration files without restarting the server.

### /forceimmediate
<br> **Usage:** `/forceimmediate`
<br> **Permission:** `CM`
<br> Allow/forbid "forced" sending of messages in area.

### /allowiniswap
<br> **Usage:** `/allowiniswap`
<br> **Permission:** `CM`
<br> Allow/forbid using iniswaps in area. 

### /kickuid
<br> **Usage:** `/kickuid <uid> <reason>`
<br> **Permission:** `KICK`
<br> Kick specific player by UID. If the * symbol is specified instead of the UID, then all players in the room will be kicked. 

### /updateban
**Usage:** `/updateban <id бана> <field> <updated info>`
<br> **Permission:** `BAN`
<br> Update specific ban. In `<field>` you need to enter what needs to be updated - time or reason, `duration` and `reason`, respectively, and in `<updated info>` - new information.

### /clearcm
**Usage:** `/clearcm`
<br> **Permission:** `KICK`
<br> Remove from all CM in area this status.

### /ipidinfo
**Usage:** `/ipidinfo <ipid>`
<br> **Permission:** `IPIDINFO`
<br> Get an information about IPID.

### /taketaked
**Usage:** `/taketaked`
<br> **Permission:** `TAKETAKED`
<br> Allow/forbid for yourself to take taked characters.

### /blind
**Usage:** `/blind <uid>`
<br> **Permission:** `MUTE`
<br> "Blinds" specific players, which makes him unable to see any messages in IC/OOC chat. 

### /unblind
**Usage:** `/unblind <uid>`
<br> **Permission:** `MUTE`
<br> Returns player his access to see messages in IC/OOC chat. 

### /sneak_mod
**Usage:** `/sneak_mod`
<br> **Permission:** `SNEAK`
<br> Hide/show your moderator status.

### /togglewuso
**Usage:** `/togglewuso`
<br> **Permission:** `WUSO`
<br> Turn on/off WUSO. Changes value of `wuso` in config.ini, be careful!

### /removewuso
**Usage:** `/removewuso <uid>`
<br> **Permission:** `WUSO`
<br> Remove mute from WUSO from specific player.

### /kickphantoms
**Usage:** `/kickphantoms`
<br> **Permission:** `NONE`
<br> Kick other your clients.
