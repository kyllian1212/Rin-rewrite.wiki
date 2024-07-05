(date format is dd/mm/yyyy)
# v2.0.7 - 05/07/2024
* adjusted countdown end time + added countdown end message

# v2.0.6 - 16/06/2024
* fixed list of presence songs that i accidentally broke

# v2.0.5 - 16/06/2024
* added a countdown for SMILE! :D in prd
* added these songs to the presence:
   * Porter Robinson: Cheerleader, KNOCK YOURSELF OUT XD, Russian Roulette
   * Po-uta: Humansongs
   * Madeon: Gonna Be Good (Live Edit), All Ur Luv (with Wavedash & Toro Y Moi)

# v2.0.4 - 10/06/2024
* fixed an error when reporting a message with attachments

# v2.0.3 - 27/04/2024
* a new update a year later! what for? just to quickly fix a vc issue related to discord's recent cdn change

# v2.0.2 - 30/04/2023
* fixed issue where the bot would crash if the person who made the bot play something in a voice channel in the first place leaves it

# v2.0.1 - 28/04/2023
* fixed an issue where bans, unbans and timeouts would not show up in the log channel if the user had a default discord avatar
* reactions should no longer cause the bot to be api rate limited (as it was previously fetching the message and the channel it was sent in every single time there was any reaction. it only fetches both if the 🚫 emoji is reacted now)
* the bot joining a voice channel should no longer reset the bot's presence
* slight labelling change when the bot disconnects from a voice channel due to inactivity (from 'connected for too long' to 'inactive for too long')

# v2.0.0 - 19/04/2023
### **new version & background code stuff**
* so much of the bot has been updated both internally and new feature wise that i think it might be worth it calling this v2.0.0 instead of v1.1.0 altogether lol
* updated discord.py from v2.0.0 to latest version v2.2.1
* added templates for embeds, notably for error stuff right now but will probably be used for many "simple" embeds in the future to simplify code
* updated most commands so that interactions are deferred - this will avoid the `(!) This interaction failed` message if the bot takes too long to respond
* some database updates - added a bot_settings table and removed the bot_version one as it was useless
* added .env.example for bot setup
* tons of code hygiene stuff - big thanks to [edwardsew](https://github.com/edwardsew) for this!

### **Musique**
* main part of the update - the bot can now play music on voice & stage channels! currently only from attachments and links containing a file (so not youtube or other streaming services, though that may come eventually). there also is a queue system so you can play multiple songs in a row. huge thanks to [toxin-x](https://github.com/toxin-x) for the help on this, notably on the metadata, queue and tracklisting part of it all
* added commands **/connect**, **/disconnect**, **/play**, **/seek**, **/pitch**, **/pause**, **/resume**, **/skip**, **/stop**, **/song**, **/queue**, **/loop**, **/shuffle** and **/move**. they are only usable when you are in a voice (or stage) channel. more details in the commands section
* the bot is able to progressively display a tracklist in a specified channel if the file is uploaded with a .json! the channel in which the tracklisting will be displayed is set via the **/set_tracklist_channel** command and it can only be edited by an administrator. this can be super useful for url fests notably!
* more fun music features coming soon!

### **moderation updates**
* the bot will now log bans, unbans and timeouts to the log channel. this is toggleable via the **/toggle_moderation_log** command
* the report function now automatically uploads attchments in logs and has a "jump to context" button to get back to where the message was in chat - again big thanks to [edwardsew](https://github.com/edwardsew)!
* added **/rename_channel** command to quickly rename a channel without having to go through the menu

### **default song library**
* added to the default song library:
  * Still Here (with the ones that I came with) by Skrillex, Porter Robinson and Bibi Bourelly
  * Musician (Part 2) by Porter Robinson
  * EZ Sea of Voices by Porter Robinson
  * For You by Madeon
  * Shuriken by Madeon
  * Pop Culture by Madeon
  * Albatros by Madeon
  * Together by Madeon

### **small bugfixes**
* fixed a bug where the kick, ban and timeout commands could only be used by members with the administrator permissions exclusively and nobody else even with the proper moderate/kick/ban permissions enabled
* fixed a bug with timeout length not working properly
* adding any reaction other than 🚫 without having set a log channel should no longer prompt the "There are no log channel set for this server" message to appear
* fixed a few inaccurate descriptions and messages
------------------------------------------------------------------------
# v1.0.5 - 31/10/2022
* added /irene which displays a cute picture (requested by https://twitter.com/pisspainting)
* added a small message about role hierarchy in the moderation stuff in case a user has a role which is higher than the one the bot has
* fixed a few moderation description inaccuracies

# v1.0.4 - 30/10/2022
* removed second sky countdown
* fixed some wording on /check_presence_queue

# v1.0.3 - 21/10/2022
* same thing

# v1.0.2 - 19/10/2022
* updated second sky 2022 poster for countdown (again)

# v1.0.1 - 16/10/2022
* added timestamps to the archive of `/check_presence_queue`
* added a 15 minute time limit for songs added via `/add_song_to_presence_queue` to avoid abuse
* updated second sky 2022 poster for countdown
* fixed a wrong link for `/help`
* fixed reports not showing up when reporting a message when a user is not on the server and/or when a user has the default discord profile picture

# v1.0.0 - 26/09/2022

### **huge bot changes**
* the entire bot has been rewritten from the ground up! with discord.py being updated to 2.0.0, it means the bot finally supports slash commands and other cool new things.
* the bot now has a sqlite database, which should help a lot in writing new features and having more flexibility/readability in the code. it will also allow the bot to finally support multiple servers instead of just the porter robinson discord
* the bot has been split into multiple files for easier code readability.

### **slash commands!!**
* the following commands are now slash commands:
  * !!info > /info
  * !!fiftyfifty > /fiftyfifty
  * !!roll > /roll
  * !!october_18 > /october_18
* !!say and !!saytts are still normal commands however and will not be slash commands

### **new features**
* **adding songs to presence queue for Rin to listen**: 
  * you can now add songs to the "presence queue" via the command **/add_song_to_presence_queue**! it's the song that will be displayed as Rin's presence (Listening to `song`). she will have a default list of songs from now on that she'll go through randomly, and whenever someone adds songs to the queue she'll switch to those after the previous one is finished until there are no more songs in the queue. 
  * this is currently only possible with spotify links but i'll look into having other streaming platforms be supported. 
  * you can only put a maximum of 3 songs in the queue at once.
  * admins can check the presence queue with **/check_presence_queue** and if anyone put any rule-breaking songs, they can delete them with **/delete_song_from_presence_queue** (this means do not add songs with offensive words in the title/artist name because we'll know and we'll know who added them). they can also interrupt the current song playing with **/interrupt_current_song**
* **/set_archive_channel, /archive and /unarchive**: allows the bot to archive channels automatically! including moving it to the category of your choice and setting the appropriate role permissions.
* **/rin_timeout, /rin_kick and /rin_ban**: allows the bot to timeout, kick, ban someone and dm them (or not) the reason. 
* **/rebuild_database**: this one is less important but if there's any issue with the bot's database or an update, this will destroy the entire database and rebuild it from scratch (which means all data in the database will be erased)

### **some cool changes**
* **/roll**: you are now able to roll any number and any dice you want instead of just a 1d6 dice (min 1d1, max 100d100)
* **!!say and !!saytts**: both are now dependant on having the "Administrator" permission instead of depending on a specific role
* deleted **!!changelog** because tbh this was a kinda useless command
* added a temporary countdown for second sky 2022 (this is specifically for PRD)

### **reporting messages**
* **/set_log_channel**: will set which channel the reported messages will go to in the server you're in.
* the report function deleting messages will now depend on if you have the "Administrator" or "Manage Messages" permissions instead of depending on a specific role.
* changed the reaction listener from `on_reaction_add` to `on_raw_reaction_add`, which means every message, no matter when it has been sent, is now able to be reported.
* displayed user roles in a reported message are now mentions (which means it should adapt in the report if a role that person has is renamed or color changed in the future)
* added message creation date/time to the report (its unix timestamped so it should display correctly depending on which timezone you're in)
* the reported date/time cannot be timestamped so i added a timezone indication

### **default song library**
* added 5 songs in the default song library:
  * The Prince by Madeon
  * Love You Back by Madeon
  * Gonna Be Good by Madeon (length not exact because it's not out yet)
  * Shepherdess by Porter Robinson
  * Everything Goes On by Porter Robinson
* fixed Particle Arts length (was 2:58 instead of 3:54)
* same thing for EON BREAK (also 2:58 instead of 3:40)

### **features planned for future versions (v1.1.0 etc.)**
those are features that were low in priority to get them out this month, or that i wasn't able to figure out how to do yet:
* support for more music platforms (apple music, soundcloud...) for **/add_song_to_presence_queue**, and members being able to delete songs they added in the queue (eg. if they added some by accident)
* song progress indicated on rin's presence
* more songs in the default song library if any super cool porter & madeon songs release by then
* **/get_pronouns_role**: allows members to set their own pronouns, creating a new role if it hasn't been added to anyone before (was planned for this version but still need to think on how to make it work in multiple servers)
* **/rename_channel**: just a quick rename channel feature shortcut instead of having to go through the discord menus etc.
* streaming music in voice chat
* word blacklisting (reporting automatically a message if it contains a blacklisted word)
* maybe some fun games stuff if i can figure it out!
* a web dashboard would be cool too but i need to figure it out and that would probably be a v2.0.0 kinda thing so itll be in a long time
* i probably can't have the bot open to add for every server because of the presence stuff but i'll figure something out eventually!
* optimizing/refactoring the code even more because i've done all this in a kinda rush LMAO including putting logging for errors and stuff
------------------------------------------------------------------------
# previous versions
the changelog for previous versions of the bot is available here: https://github.com/kyllian1212/Rin/blob/master/changelog.md