Shown commands are related somehow to messages.

### /pos 
**Usage:** `/pos <position>`
<br> **Permission:** `NONE`
<br> Relocate in specific position.

### /forcepos 
**Usage:** `/forcepos <position> <uid>`
<br> **Permission:** `CM`
<br> Forcibly move the clients to the specified position. If you specify *, then all clients in the area will be moved. 

### /switch
**Usage:** `/switch <char id>`
<br> **Permission:** `NONE`
<br> Change a character.

### /randomchar
**Usage:** `/randomchar`
<br> **Permission:** `NONE`
<br> Change a character to random.

### /g
**Usage:** `/g <message>`
<br> **Permission:** `NONE`
<br> Send a global message in OOC chat.

### /toggleglobal
**Usage:** `/toggleglobal`
<br> **Permission:** `NONE`
<br> Turn on/off the ability to receive global messages.

### /pm
**Usage:** `/pm <uid> <message>`
<br> **Permission:** `NONE`
<br> Send a private message to the client.

### /need
**Usage:** `/need <message>`
<br> **Permission:** `NONE`
<br> Send a global message about that you need something. For example, players for casing.

### /m
**Usage:** `/m <message>`
<br> **Permission:** `MODCHAT`
<br> Send message in the secret chat, available only for moderators.

### /gimp
**Usage:** `/gimp <uid>`
<br> **Permission:** `MUTE`
<br> Start replacing the client's messages with random ones. Random messages can be configured in config/text/gimp.txt

### /ungimp
**Usage:** `/ungimp <uid>`
<br> **Permission:** `MUTE`
<br> Stop replacing the client's messages with random ones.

### /disemvowel
**Usage:** `/disemvowel <uid>`
<br> **Permission:** `MUTE`
<br> Start deleting all vowels from the messages of the client.

### /undisemvowel
**Usage:** `/undisemvowel <uid>`
<br> **Permission:** `MUTE`
<br> Stop deleting all vowels from the messages of the client.

### /shake
**Usage:** `/shake <uid>`
<br> **Permission:** `MUTE`
<br> Start moving the words in the messages of the client randomly.

### /unshake
**Usage:** `/unshake <uid>`
<br> **Permission:** `MUTE`
<br> Stop moving the words in the messages of the client randomly.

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
<br> Allow the client choose only certain characters. If characters are not mentioned, then player can't change character.

### /uncharcurse
**Usage:** `/uncharcurse <uid>`
<br> **Permission:** `MUTE`
<br> Allow the client to select all characters.

### /firstperson
**Usage:** `/firstperson`
<br> **Permission:** `NONE`
<br> Turn on/off sending messages from the "first person".

### /sneak
**Usage:** `/sneak`
<br> **Permission:** `NONE`
<br> Turn on/off sending messages, when you move around the areas or disconnect from the server.

### /g_hub
**Usage:** `/g_hub <message>`
<br> **Permission:** `NONE`
<br> Send a global OOC chat message that will be visible to players located in the same hub as the sender.
