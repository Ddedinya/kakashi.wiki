One of the changes in kakashi is the so-called "Chill Mod" and a kind of automoderator.

### Chill Mod
<br> Chill Mod is an area mode that reduces the number of characters that can be in one message, and also disables players from using shouts.
<br> The number of characters is regulated in config.ini, in the "maximum_characters_chillmod" parameter.

### Automoderator
<br> The automoderator currently only knows how to punish players for flooding. How does it work?
<br> When the first five messages are sent, the server records the time at which these messages were sent. When sending the sixth message, the server subtracts the time of sending the first message from the time of sending the fifth message. If the received number is less than the number specified in the server settings (config.ini, "automodtrigseconds" parameter), then the automoderator is already taken as a punishment.
<br> First, the intruder gets a warn. After the expiration of the time specified in the server settings (config.ini, "automodwarnterm" parameter), one warn is removed, if during this time the auto-moderator is no longer disturbed. If the offender receives 3 warns, then the automoderator will punish the player.
<br> The next punishment depends on whether the offender has previously received a punishment from an automoderator. This information is taken from the file akashi.db, from the "HAZNUM" value in the "automod" table.
<br> 0 or 1 - mute.
<br> 2 - kick.
<br> 3 - ban. The ban period is configured in the server settings (config.ini, "automodbanduration" parameter).
