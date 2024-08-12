Shown commands are related to areas management.

### /cm
**Usage:** `/cm [uid]`
<br> **Permission:** `NONE`
<br> Gain CM status in area. If client's UID is mentioned they will get CM. The number of CM is unlimited.

### /uncm
**Usage:** `/uncm [uid]`
<br> **Permission:** `CM`
<br> Remove CM status from yourself. If user with `UNCM` permission access mentions client's UID, they CM status will be removed.

### /invite
**Usage:** `/invite <uid>`
<br> **Permission:** `CM`
<br> Invite the client in the area, letting them access to write in IC if the area locked/muted.

### /uninvite
**Usage:** `/uninvite <uid>`
<br> **Permission:** `CM`
<br> Uninvite the client from the area, forbidding them to write in IC if they area locked/muted.

### /area_lock
<br> **Usage:** `/area_lock`
<br> **Permission:** `CM`
<br> Lock area. It can be entered only by invited clients. Users with `BYPASS_LOCKS` right can enter room with no restrictions, not being depended if they're invited or not.

### /area_spectate
**Usage:** `/area_spectate`
<br> **Permission:** `CM`
<br> Mute area, making every clients, who is not invited forbidden to write in IC chat. Users with `BYPASS_LOCKS` right can write in IC with no restrictions, not being depended if they're invited or not.

### /area_mute
**Usage:** `/area_mute`
<br> **Permission:** `CM`
<br> Does the same as /area_spectate, but doesn't invite the clients which were in area.

### /area_unlock 
**Usage:** `/area_unlock`
<br> **Permission:** `CM`
<br> Unlock/unmute area.

### /getareas
**Usage:** `/getareas`
<br> **Permission:** `NONE`
<br> Get a list about all players in all areas of the hub.

### /getareas
**Usage:** `/getareas`
<br> **Permission:** `NONE`
<br> Get a list about all players in all areas of the server.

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
<br> Kick the client from area. They will go to the zero area. If using *, everyone will be kicked.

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
<br> Allow/forbid sending a message, that the client receives, when they move to the area.

### /clearmessage
**Usage:** `/clearmessage`
<br> **Permission:** `CM`
<br> Deteles the message, that the client receives, when they move to the area.

### /areamessage
**Usage:** `/areamessage [Message]`
<br> **Permission:** `CM`
<br> Browse or write a message, that the client receives, when they move to the area.

### /togglechillmod
**Usage:** `/togglechillmod`
<br> **Permission:** `CM`
<br> Turn on/off Chill Mod in current area.

### /toggleautomod
**Usage:** `/toggleautomod`
<br> **Permission:** `CM`
<br>  Turn on/off Automod in current area.

### /togglefloodguard
**Usage:** `/togglefloodguard`
<br> **Permission:** `CM`
<br>  Turn on/off floodguard in current area.

### /toggleprotected
**Usage:** `/toggleprotected`
<br> **Permission:** `GM`
<br>  Allow/forbid gaining CM status in current area.

### /renamearea
**Usage:** `/renamearea <new name>`
<br> **Permission:** `GM`
<br>  Rename current area.

### /createarea
**Usage:** `/createarea <name>`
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
<br>  Save areas in the new file. File is saved as areas_filename.ini. For saving areas user must have `SAVEAREA` right or he must have permission to save, which is given by moderator. 

### /permitareasaving
**Usage:** `/permitareasaving <uid>`
<br> **Permission:** `GM`
<br>  Allow specified player save areas one time.

### /togglestatus
**Usage:** `/togglestatus`
<br> **Permission:** `CM`
<br>  Allow/deny change status in current area.

### /toggleautocap
**Usage:** `/toggleautocap`
<br> **Permission:** `CM`
<br>  Toggle whether all messages will start with a capital letter and end with a period automatically or not in the area.
