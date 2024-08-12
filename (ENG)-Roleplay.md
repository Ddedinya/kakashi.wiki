Shown commands are related with roleplay.

### /flip
**Usage:** `/flip`
<br> **Permission:** `NONE`
<br> Flip a coin. Result is sent in OOC chat to all clients in the area.

### /roll
**Usage:** `/roll [faces] [dices]`
<br> **Permission:** `NONE`
<br> Roll a dice. Result are sent in OOC chat to all clients in the area.

### /rollp
**Usage:** `/rollp [faces] [dices]`
<br> **Permission:** `NONE`
<br> Roll a dice. Result are sent in OOC only to the client who used the command and area's CMs.

### /timer
**Usage:** `/timer [<timer>] [<hh>:<mm>:<ss>|start|pause OR stop|hide OR unset]`
<br> **Permission:** `CM`
<br> Get or set timer. First argument is timer [0-4, where '0' is global timer, and '1-3' are timers in areas.]. The second argument can be used to set the timer time, start, stop or finish work, hide or reset the timer.

### /subtheme
**Usage:** `/subtheme <name>`
<br> **Permission:** `CM`
<br> Change the subtheme for all players in area.

### /notecard
**Usage:** `/notecard <message>`
<br> **Permission:** `NONE`
<br> Write something down in a notebook. No one sees the entry in the notebook until the CM opens all the entries in the room.

### /notecard_reveal 
<br> **Usage:** `/notecard_reveal`
<br> **Permission:** `CM`
<br> Reveal all entries in notebooks in area. 

### /notecard_clear
<br> **Usage:** `/notecard_clear`
<br> **Permission:** `NONE`
<br> Clear your notebook. 

### /8ball
**Usage:** `/8ball <question>`
<br> **Permission:** `NONE`
<br> Ask the magic ball a question!

### /vote
**Usage:** `/vote [uid]`
<br> **Permission:** `NONE`
<br> Start/end forced voting or vote for a "candidate". To start/end voting, you need to use the command without arguments (you need the permission `CM`). To vote for a "candidate", you need to specify their UID.

### /scoreboard
**Usage:** `/scoreboard`
<br> **Permission:** `CM`
<br> Get a list of scores for invited clients in the area.

### /givescore
**Usage:** `/givescore [uid] (score count)`
<br> **Permission:** `CM`
<br> Add score(-s) to the client.

### /takescore
**Usage:** `/takescore [uid] (score count)`
<br> **Permission:** `CM`
<br> Take away score(-s) to the client.
