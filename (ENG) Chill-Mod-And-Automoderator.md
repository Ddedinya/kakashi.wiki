Some of the changes in kakashi compared to the original program - Chill Mod, automoderator and WUSO.

### Chill Mod
Chill Mod - is a special mode in area, which decreases (or opposite, all depends on server settings) amount of characters in one message in IC/OOC chat. Can be useful when creating area for quiet conversations.

### Automoderator
Automoderator - primitive realization for automatic server moderation.  Automodrator was called to decrease amount of flood on server in areas where is flood... to put it mildly, it is not welcome. 
Automoderator compares the time between sending messages, and if the time difference between the two messages sent is smaller than, for example, 0.6 seconds, then the automoderator issues a warn, which is a warning to the player that does not limit him in any way, but lets him know that he started writing too fast. After, for example, 30 minutes from the last warn, the number of warns decreases by one, and after 30 minutes from that moment, the number of warns will decrease again. In turn, the player can get up to three varns. 
If players gets 3 warns then automoderator starts his dirty job, namely - punishes the player. And the player's "danger" system helps him. In akashi.db there is special number on player, which references on his 'danger', and the automoderator, based on this number, chooses the punishment for the player: 
- If the player has not been in the database table before, or the "danger level" is equal to 1, then the player receives a mute.
- If the 'danger level' equals 2 then the player will be kicked from server. 
- If the 'danger level' equals 3 then the player will be banned. For exmaple, for a week.

### WUSO
WUSO (Or Web Users Spectate Only. Stupid name, I think) - server mode, when he automaticly mutes players, entered from webAO, the players itself can use modcall to let moderators unmute them. 
Why do we need such a mode at all? You can easily avoid bans with webAO. Even hardware bans. And there are cases when someone, constantly bypassing bans through webAO, interferes with the rest. And what to do, if you need webAO, and there is still such people? Use WUSO when such a person starts his activity! He can't do anything if he finds himself in a situation where the server immediately makes him muted! 
