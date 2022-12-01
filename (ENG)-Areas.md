Shown commands are related to areas management.

### /cm
**Usage:** `/cm [uid]`
<br> **Permission:** `NONE`
<br> Gain CM status in area. If playes UID is mentioned he will get CM too. The number of CM is unlimited.

### /uncm
**Usage:** `/uncm [uid]`
<br> **Permission:** `CM`
<br> Remove CM status from yourself. If user with `UNCM` permission access mentions player UID his CM status will be removed too.

### /invite
**Usage:** `/invite <uid>`
<br> **Permission:** `CM`
<br> Invite selected player in area, letting him access to write in IC if area locked/muted.

### /uninvite
**Usage:** `/uninvite <uid>`
<br> **Permission:** `CM`
<br> Uninvite selected player from area, forbidding him to write in IC if area locked/muted.

### /area_lock
<br> **Usage:** `/area_lock`
<br> **Permission:** `CM`
<br> Lock area. It can be entered only by invited players. Users with `BYPASS_LOCKS` accees can enter room with no restrictions, not being depended if they're invited or not.

### /area_spectate
**Usage:** `/area_spectate`
<br> **Permission:** `CM`
<br> Mute area, making every player who is not invited forbidden to write in IC chat. Users with `BYPASS_LOCKS` can write in IC with no restrictions, not being depended if they're invited or not.

### /area_mute
**Usage:** `/area_mute`
<br> **Permission:** `CM`
<br> Does the same as /area_spectate, but doesn't invite players which were in area.

### /area_unlock 
**Usage:** `/area_unlock`
<br> **Permission:** `CM`
<br> Unlock/unmute room.

### /getareas
**Usage:** `/getareas`
<br> **Permission:** `NONE`
<br> Get a list about all players in all areas in hub.

### /getareas
**Usage:** `/getareas`
<br> **Permission:** `NONE`
<br> Get a list about all players in all areas.

### /getarea
**Usage:** `/getarea`
<br> **Permission:** `NONE`
<br> Get a list about all players in current area.
### /area
**Usage:** `/area <id>`
<br> **Permission:** `NONE`
<br> Change area to specified.

### /area_kick 
<br> **Usage:** `/area_kick <uid or *>`
<br> **Permission:** `CM`
<br> Kick specified player from area. He will go to the zero area. If using *, everyone will be kicked.

### /bg
<br> **Usage:** `/bg <background name>`
<br> **Permission:** `NONE`
<br> Change background to the specified one.

### /bgs
<br> **Usage:** `/bgs`
<br> **Permission:** `NONE`
<br> Get a list about all backgrounds on server.

### /currentbg
<br> **Usage:** `/currentbg`
<br> **Permission:** `NONE`
<br> Get a name about current background.

### /bglock
**Usage:** `/bglock`
<br> **Permission:** `CM`
<br> Forbid everyone to change background in area. The ones who can change them is CM.

### /bgunlock
**Usage:** `/bgunlock`
<br> **Permission:** `CM`
<br> Allow everyone to change backgrounds in current area.

### /status
**Usage:** `/status {idle|rp|casing|looking-for-players OR lfp|recess|gaming}`
<br> **Permission:** `NONE`
<br> Expose needed status in area.

### /judgelog
**Usage:** `/judgelog`
<br> **Permission:** `CM`
<br> Get a list about last 10 interactions with WTCE buttons.

### /togglemessage
**Usage:** `/togglemessage`
<br> **Permission:** `CM`
<br> Allow/forbid sending a message, that player receives, when shifts to room.

### /clearmessage
**Usage:** `/clearmessage`
<br> **Permission:** `CM`
<br> Deteles the message, that player receives, when shifts to room.

### /areamessage
**Usage:** `/areamessage [Message]`
<br> **Permission:** `CM`
<br> Browse or write a message, that player receives, when shifts to room.

### /togglechillmod
**Usage:** `/togglechillmod`
<br> **Permission:** `CM`
<br> Turn on/off Chill Mod in current area.

### /toggleautomod
**Usage:** `/toggleautomod`
<br> **Permission:** `CM`
<br>  Turn on/off automodetator in current area.

### /togglefloodguard
**Usage:** `/togglefloodguard`
<br> **Permission:** `CM`
<br>  Turn on/off floodguard in current area.

### /toggleprotected
**Usage:** `/toggleprotected`
<br> **Permission:** `GM`
<br>  Allow/forbid gaining CM status in current area.

### /renamearea
**Usage:** `/renamearea <название>`
<br> **Permission:** `GM`
<br>  Rename current area.

### /createarea
**Usage:** `/createarea <название>`
<br> **Permission:** `GM`
<br>  Create new area.

### /removearea
**Usage:** `/removearea <id>`
<br> **Permission:** `GM`
<br>  Delete specified area.

### /swapareas
**Usage:** `/swapareas <id> <id>`
<br> **Permission:** `GM`
<br>  Swap the 2 specified areas.

### /saveareas
**Usage:** `/saveareas <filename>`
<br> **Permission:** `NONE`
<br>  Save areas in new file. File is saved as areas_filename.ini. For saving areas user must have `SAVEAREA` access or he must have permission to save, which is given by moderator. 

### /permitareasaving
**Usage:** `/permitareasaving <uid>`
<br> **Permission:** `GM`
<br>  Allow specified player save areas one time.

### /togglestatus
**Usage:** `/togglestatus`
<br> **Permission:** `CM`
<br>  Allow/deny change status in current area.
