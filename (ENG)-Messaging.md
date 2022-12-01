Shown commands are related somehow to messages.

### /pos 
**Usage:** `/pos <position>`
<br> **Permission:** `NONE`
<br> Relocate in specific position.

### /forcepos 
**Usage:** `/forcepos <position> <uid>`
<br> **Permission:** `CM`
<br> Forcibly move the player to the specified position. If you specify *, then all players will be moved. 

### /switch
**Usage:** `/switch <char id>`
<br> **Permission:** `NONE`
<br> Change character.

### /randomchar
**Usage:** `/randomchar`
<br> **Permission:** `NONE`
<br> Change character to random.

### /g
**Usage:** `/g <message>`
<br> **Permission:** `NONE`
<br> Send global message in OOC chat.

### /toggleglobal
**Usage:** `/toggleglobal`
<br> **Permission:** `NONE`
<br> Turn on/off the ability to receive global messages.

### /pm
**Usage:** `/pm <uid> <message>`
<br> **Permission:** `NONE`
<br> Send private message specified player.

### /need
**Usage:** `/need <message>`
<br> **Permission:** `NONE`
<br> Send global message about that you need something. For example, players for casing.

### /m
**Usage:** `/m <message>`
<br> **Permission:** `MODCHAT`
<br> Send message in secret chat, available only for moderators.

### /gimp
**Usage:** `/gimp <uid>`
<br> **Permission:** `MUTE`
<br> Start replacing the specified player's messages with random ones. Random messages can be configured in config/text/gimp.txt

### /ungimp
**Usage:** `/ungimp <uid>`
<br> **Permission:** `MUTE`
<br> Stop replacing the specified player's messages with random ones.

### /disemvowel
**Usage:** `/disemvowel <uid>`
<br> **Permission:** `MUTE`
<br> Start deleting all vowels from the messages of the specified player.

### /undisemvowel
**Usage:** `/undisemvowel <uid>`
<br> **Permission:** `MUTE`
<br> Stop deleting all vowels from the messages of the specified player.

### /shake
**Usage:** `/shake <uid>`
<br> **Permission:** `MUTE`
<br> Start moving the words in the messages of the specified player in places.

### /unshake
**Usage:** `/unshake <uid>`
<br> **Permission:** `MUTE`
<br> Stop moving the words in the messages of the specified player in places.

### /afk
**Usage:** `/afk`
<br> **Permission:** `NONE`
<br> Show that you are AFK.

### /mutepm
**Usage:** `/mutepm`
<br> **Permission:** `NONE`
<br> Turn on/off ability to receive private messages.

### /toggleadverts
**Usage:** `/toggleadverts`
<br> **Permission:** `NONE`
<br> Turn on/off ability to recieve messages, which are sended by `/need`. 

### /charcurse
**Usage:** `/charcurse <uid> [char1,char2,...]`
<br> **Permission:** `MUTE`
<br> Allow specified player choose only certain characters. If characters are not mentioned, then player can't change character.

### /uncharcurse
**Usage:** `/uncharcurse <uid>`
<br> **Permission:** `MUTE`
<br> Allow the specified player to select all characters.

### /firstperson
**Usage:** `/firstperson`
<br> **Permission:** `NONE`
<br> Turn on/off sending messages from the "first person".

### /sneak
**Usage:** `/sneak`
<br> **Permission:** `NONE`
<br> Turn on/off sending messages, when you move around the rooms or disconnect from the server.

### /g_hub
**Usage:** `/g_hub <message>`
<br> **Permission:** `NONE`
<br> Send a global OOC chat message that will be visible to players located in the same hub as the sender.
