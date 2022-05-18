## Discord Bot Settings
3DS-Link-Trade.exe is built to use Discord slash commands so you will need the bot to have application scoped settings when generating a discord developer invite. Select the following scopes while generating a 0auth2 invite:

![image](https://user-images.githubusercontent.com/69258135/168952397-492da809-e890-496c-9f54-75f010b8a05d.png)


Permissions depends on how you have your server set up... but for the bot to properly work it requires the following perms in the channel(s) it should work in:

* View Channel
* Manage Channel (for channel changer)
* Manage Permissions (for channel locker)
* Send Messages
* Attach Files
* Manage Messages
* Read Message History

## Slash Commands
In the bot channel(s) use / to pull up the discord slash command menu, if connected properly and working as intended the bot should show up as an option in the slash menu, select the bot to see the command options

Command List as of May.17.2022

* addfc - User provides their 12 digit 2/3DS friend code - bot prompts user to add the bot back

* addtradechannel - Owner only command to add a channel as an authorized trade channel

* addwtchannel - Owner only command to add a channel as an authorized trade channel

* convert - Builds a .pk7 using the provided showdown set

* dump - Makes .pk7 files from the displayed pokemon during a LinkTrade protocol

* hi - Makes the bot say hello

* leavequeue - Removes users request from the Link-Trade queue

* queueclear- Owner only command that Thanos's the entire queue

* queuelist - Displays a List of users in queue

* trade - using your trainer name and a showdownset or .pk7 the bot uses previously added FC to search Guestlist for user and trades the requested pokemon via link trade


![image](https://user-images.githubusercontent.com/69258135/168955136-f17b0a2b-8236-424e-9f9a-c571b4e55ac0.png)


