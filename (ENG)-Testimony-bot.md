Testimony bot is a special bot in the server, which write testimony automatically and playback it. This bot makes eaiser hosting cases for CMs, because they don't need to repeat the testimony by yourself during cross-examination.

To for CM start using Testimony bot, need to move to `wit` position and use /testify command. The command starts testimony recording, and moving to `wit` position needing because the bot records testimony only with this position.

When testimony ends, you need to use /pause command to stop its recording. After that you can start cross-examination with /examine command. During the cross-examination every client can browse testimony, sending ">" or "<" at IC chat. To end cross-examination, you need to use /pause command again.

If you need to add a new testimony part, so use /add command and send a message in IC chat. A new message will be inserted BEFORE current testimony part. If you need to delete testimony part, so select needed one and use /delete command.

If you need to save testimony on the server's storage, so ask moderator do it or give to you permission to save testimony and use /savetestimony [testimony name] command.

If testimony is saved on the server's storage, so it can be loaded with /loadtestimony [testimony name] command.