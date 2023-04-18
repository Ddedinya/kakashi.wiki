Shown commands are related with casing.

### /doc
**Usage:** `/doc <text>`
<br> **Permission:** `NONE`
<br> Set the document of the area. It can be text or URL link.

### /cleardoc
**Usage:** `/cleardoc`
<br> **Permission:** `NONE`
<br> Clear the document of the area.

### /evidence_mod
**Usage:** `/evidence_mod <mod>`
<br> **Permission:** `CM`
<br> Change evidence mode in the area. 

### /currentevimod
**Usage:** `/currentevimod`
<br> **Permission:** `CM`
<br> Get the current evidence mode.

### /evidence_swap
**Usage:** `/evidence_swap <evidence1 id> <evidence2 id>`
<br> **Permission:** `CM`
<br> Swap the two specified evidences. 

### /testify
**Usage:** `/testify`
<br> **Permission:** `CM`
<br> Start testimony recording in area. Any IC message, sended from `wit` position will be recorded. 

### /examine
**Usage:** `/examine`
<br> **Permission:** `CM`
<br> Start playback of the last recorded testimony. You can skip them by sending `>` and `<` and, for examle, `>[statement id]` in IC chat. 

### /update
**Usage:** `/update`
<br> **Permission:** `CM`
<br> Update current showing message from recorded testimony. Next IC message replaces this message.

### /delete
**Usage:** `/delete`
<br> **Permission:** `CM`
<br> Delete current showing message from recorded testimony.

### /add
**Usage:** `/add`
<br> **Permission:** `CM`
<br> Add new message in recorded testimony. Next IC message will be added.

### /pause
**Usage:** `/pause`
<br> **Permission:** `CM`
<br> Stop playback of recorded testimony.

### /testimony
**Usage:** `/testimony`
<br> **Permission:** `NONE`
<br> Sends a list of the current testimony statements. 

### /savetestimony
**Usage:** `/savetestimony <filename>`
<br> **Permission:** `NONE`
<br> Save recorded testimony in a file on server. You need `SAVETEST` permission or permission to save, issued by the moderator.

### /loadtestimony
**Usage:** `/loadtestimony <filename>`
<br> **Permission:** `CM`
<br> Load saved on server testimony.

### /permitsaving
**Usage:** `/permitsaving <uid>`
<br> **Permission:** `MODCHAT`
<br> Lets specified player save testimony one time.
