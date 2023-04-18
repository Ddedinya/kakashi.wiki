Some of the changes in kakashi compared to the original program - Chill Mod, Automod and WUSO.

### Chill Mod
Chill Mod - is a special mode in area, which decreases (or opposite, all depends on server settings) amount of characters in one message in IC/OOC chat. Can be useful when creating area for quiet conversations.

### Auto Mod
Auto Mod - primitive realization for automatic server moderation. Automod was called to decrease amount of flood on server in areas where is flood... to put it mildly, it is not welcome. 
Auto Mod compares the time between sending messages and in the case with IC chat counting the time, which need for "speaking" the message. if the time difference between the two messages sent is smaller than, for example, 0.6 seconds, then the Auto Mod issues a warn, which is a warning to the client that does not limit they, but lets them know that he started writing too fast. After some time a warn will be removed.
If the client gets 3 warns then Auto Mod starts its dirty job, namely - punishes the client. And the client's "danger" system helps it. In akashi.db there is special number on client, which references on his 'danger', and the automoderator, based on this number, chooses the punishment for the client: 
- If the player has not been in the database table before, or the "danger level" is equal to 1, then the client receives a mute.
- If the 'danger level' equals 2 then the client will be kicked from server. 
- If the 'danger level' equals 3 then the client will be banned. For example, for a week.

### WUSO
WUSO (Or Web Users Spectate Only. Stupid name, I think) - server mode, when he automaticly mutes players, entered from webAO, the players itself can use modcall to let moderators unmute them. 
Why do we need such a mode at all? You can easily avoid bans with webAO. Even hardware bans. And there are cases when someone, constantly bypassing bans through webAO, interferes with the rest. And what to do, if you need webAO, and there is still such people? Use WUSO when such a person starts his activity. He can't do anything if he finds himself in a situation where the server immediately makes him muted.
