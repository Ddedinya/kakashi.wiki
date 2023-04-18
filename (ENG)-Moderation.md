Shown commands are related with moderation on server.
### /help
**Usage:** `/help [category]`
<br> **Permission:** `NONE`
<br> Get a brief summary of the commands.

### /motd
**Usage:** `/motd [message]`
<br> **Permission:** `NONE`
<br> Get a server MOTD. If user has `MOTD` permission, they can redact MOTD with this command.

### /about
**Usage:** `/about`
<br> **Permission:** `NONE`
<br> Get a brief summary about kakashi.

### /mods
**Usage:** `/mods`
<br> **Permission:** `NONE`
<br> Get a list about moderators on the server.

### /ban
**Usage:** `/ban <ipid> <duration> <reason>`
<br> **Permission:** `BAN`
<br> Ban the client. Ban is given through IP-address and hardware. The duration of the ban is indicated either by the word `perma`, if a permanent ban is needed, or by the time in the format `YYyWWwDDdHHhMMmSSs`, where YY is years, WW is weeks, DD is days, HH is hours, MM is minutes, SS is seconds. For example, `1h30m` is a ban for an hour and a half.

### /unban
**Usage:** `/unban <id>`
<br> **Permission:** `BAN`
<br> Invalidate the ban in the server database.

### /kick
**Usage:** `/kick <ipid> <reason>`
<br> **Permission:** `KICK`
<br> Kick all clientss, which are connected from specific IPID.

### /mute
**Usage:** `/mute <uid>`
<br> **Permission:** `MUTE`
<br> Mute the client in IC chat.

### /unmute
**Usage:** `/unmute <uid>`
<br> **Permission:** `MUTE`
<br> Unmute the client in IC chat. 

### /ooc_mute
<br> **Usage:** `/ooc_mute <uid>`
<br> **Permission:** `MUTE`
<br> Mute the client in OOC chat.

### /ooc_unmute
<br> **Usage:** `/ooc_unmute <uid>`
<br> **Permission:** `MUTE`
<br> Unmute the client in OOC chat.

### /blockwtce
<br> **Usage:** `/blockwtce <uid>`
<br> **Permission:** `MUTE`
<br> Forbid the client to use WTCE buttons.

### /unblockwtce
<br> **Usage:** `/unblockwtce <uid>`
<br> **Permission:** `MUTE`
<br> Allow the client to use WTCE buttons.

### /bans
**Usage:** `/bans`
<br> **Permission:** `BAN`
<br> Get a list about 5 recent bans.

### /allowblankposting
<br> **Usage:** `/allowblankposting`
<br> **Permission:** `MODCHAT`
<br> Allow/forbid sending blank messages in the area.

### /baninfo
**Usage:** `/baninfo <ban id> OR {ban id|ipid|hdid} {"ban id"|"ipid"|"hdid"}`
<br> **Permission:** `BAN`
<br> Get an information about ban via ID, IPID or HDID.

### /reload
**Usage:** `/reload`
<br> **Permission:** `SUPER`
<br> Apply changes to the main configuration files without restarting the server.

### /forceimmediate
<br> **Usage:** `/forceimmediate`
<br> **Permission:** `CM`
<br> Allow/forbid "forced" sending of messages in the area.

### /allowiniswap
<br> **Usage:** `/allowiniswap`
<br> **Permission:** `CM`
<br> Allow/forbid using iniswaps in the area. 

### /kickuid
<br> **Usage:** `/kickuid <uid> <reason>`
<br> **Permission:** `KICK`
<br> Kick the client by UID. If the * symbol is specified instead of the UID, then all clients in the area will be kicked. 

### /updateban
**Usage:** `/updateban <ban id> <field> <updated info>`
<br> **Permission:** `BAN`
<br> Update specific ban. In `<field>` you need to enter what needs to be updated - time or reason, `duration` and `reason`, respectively, and in `<updated info>` - new information.

### /clearcm
**Usage:** `/clearcm`
<br> **Permission:** `KICK`
<br> Remove from all CM in the area this status.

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
<br> "Blind" the client, make they unable to see any messages in IC/OOC chat. 

### /unblind
**Usage:** `/unblind <uid>`
<br> **Permission:** `MUTE`
<br> Allow the client to see messages in IC/OOC chat. 

### /sneak_mod
**Usage:** `/sneak_mod`
<br> **Permission:** `SNEAK`
<br> Hide/show your moderator status.

### /togglewuso
**Usage:** `/togglewuso`
<br> **Permission:** `WUSO`
<br> Turn on/off WUSO. It changes value of `wuso` in config.ini, be careful!

### /removewuso
**Usage:** `/removewuso <uid>`
<br> **Permission:** `WUSO`
<br> Remove mute from WUSO from the client.

### /kickphantoms
**Usage:** `/kickphantoms`
<br> **Permission:** `NONE`
<br> Kick other your clients.
