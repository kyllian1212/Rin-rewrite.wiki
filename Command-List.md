# Commands

Note: permissions needed are "or" (meaning that for example if "Administrator" and "Timeout Members" is indicated, you only need one of those to use the command)

## Bot Settings
### /set_archive_role
Sets the role which serves for having people see archived channels.

*Permissions needed:*
* Administrator

*Parameters:*
* **role:** The archive role in the server

***

### /set_log_channel
Sets the channel which serves as a log for admins.

*Permissions needed:*
* Administrator

*Parameters:*
* **channel:** The channel in which reports are sent

***

### /rebuild_database
Deletes the database of the bot entirely and rebuilds it. **THIS ENTIRELY CLEARS THE DATABASE OF THE BOT SO IT MUST BE USED AS A LAST RESORT AND IF YOU HAVE A BACKUP**

*Permissions needed:*
* Bot owner

## Moderation & Server Settings
### /rin_timeout
Times out a member (for up to 28 days) and DMs them (or not).

*Permissions needed:*
* Administrator
* Timeout Members

*Parameters:*
* **member:** Member to be timed out (required)
* **timeout_length_days:** Length of the timeout in days (28 days max.)
* **timeout_length_hours:** Length of the timeout in hours
* **timeout_length_minutes:** Length of the timeout in minutes
* **reason:** Reason for timing out the user. This is the one that will be displayed in the Audit Log but also DM'd to the member if dm is at True. By default no reason.
* **dm:** Sets if the user will be DM'd about the time out. False by default.

***

### /rin_kick
Kicks a member and DMs them (or not).

*Permissions needed:*
* Administrator
* Kick Members

*Parameters:*
* **member:** Member to be kicked (required)
* **reason:** Reason for kicking the user. This is the one that will be displayed in the Audit Log but also DM'd to the member if dm is at True. By default no reason.
* **dm:** Sets if the user will be DM'd about the kick. False by default.

***

### /rin_ban
Bans a member and DMs them (or not).

*Permissions needed:*
* Administrator
* Ban Members

*Parameters:*
* **member:** Member to be banned (required)
* **delete_message_days:** Sets that messages less than x days will be deleted. By default 0 (none), max. 7.
* **reason:** Reason for banning the user. This is the one that will be displayed in the Audit Log but also DM'd to the member if dm is at True. By default no reason.
* **dm:** Sets if the user will be DM'd about the kick. False by default.

***

### /archive
Archives the channel this command is executed from, setting the appropriate permissions and moving it to the category of your choice.

*Permissions needed:*
* Administrator
* Manage Channels

*Parameters:*
* **category:** Sets the category in which the channel will be moved to (at the top). Required.

*** 

### /unarchive
Unarchives the channel this command is executed from, removing the archive role permissions and making it available to everyone again.

*Permissions needed:*
* Administrator
* Manage Channels

*Parameters:*
* **category:** Sets the category in which the channel will be moved to (at the bottom). Required.

## Fun
### /fiftyfifty
Randomly chooses between 'Yes' or 'No', with an exact 50% probabilty on each side.

***

### /roll
Rolls a dice (1d6 by default).

*Parameters:*
* **number_of_dices**: Number of dices that will be thrown. By default 1, min. 1, max. 100.
* **number_of_sides**: Number of sides each dice will have. By default 6, min. 1, max. 100.

***

### /october18
Displays Rin's dad message to her.

***

### !!say <text>
Makes the bot say anything.

*Permissions needed:*
* Administrator

***

### !!saytts <text>
Makes the bot say anything (but with text-to-speech).

*Permissions needed:*
* Administrator

***

## Other
### /info
Displays the bot info.


