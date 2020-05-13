# Intro:
I will be going over how to setup this bot on your plex server. 
We will be using [PM2](https://pm2.keymetrics.io/docs/usage/quick-start/) to keep the bot running. 
This is obviously not the only way to get this running but it was what I used and found the easiest.
Alternatively you can check this link out [Ways to host discord bot](https://www.writebots.com/discord-bot-hosting/#Self-Hosting).

# Prerequisites:
1. Have a discord bot token ready. -> Follow this [guide](https://discordpy.readthedocs.io/en/latest/discord.html) on how to get that. 

Note: When inviting the bot to your discord server make sure it has “Administrator” permission.

Also while you are at it, lets grab the role id. This is the role that will trigger the bot to get the email from the user and invite the to Plex

Note: Bot only works when someone is given this role and won't message the user if they already have this role. 
1. Enable developer mode in your discord app (Discord settings -> Appearance -> Enable developer mode)
2. Click on a user that has the role you want. 
3. Right click on the role and select "Copy ID"

Store the discord token and the role id. We will be using these later. 
 
Plex stuff: 

Go to your plex settings -> your server settings -> general -> Friendly name. Copy that. We need it exactly how it is. 

Do the same for the names of the libraries you want that user to have access to. By clicking manage library -> edit -> and copying the name. 

Make a Webhook in a discord channel. And copy the url. This is for logging purposes. The bot will send a message here with the email address that gets added to plex.   

Follow the steps below to paste all of this into the bot. 

# Filling out settings in Invitarr.py 
Read Prerequisites on how to get all of this. 

1. Paste the discord bot token into ''. 
Example: `Discord_bot_token = 'XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'`
2. Paste in the role id. Since this is an Int do not use ''.  
Example: `roleID = XXXXXXXXXXXXXXX`
3. Enter your plex username into the Apostrophes ''. 
4. Enter your plex Password into the Apostrophes ''.
5. Enter your plex server name into the Apostrophes ''. 
6. Enter your plex libraries into the python list. 
Example: `["in here","in here","in here"]`
7. Lastly enter the discord webhook url into the Apostrophes ''. 

Here is what mine looks like: 

![Settings](https://github.com/Sleepingpirates/Invitarr/blob/master/Screenshots/ss3.png)

# Steps: (Linux)
1. Have Python and pip installed on your machine. 
2. Simply clone my Repo -> `git clone https://github.com/Sleepingpirates/Invitarr.git`
3. Run 'sudo pip install requirements.txt' 
4. Open up Invitarr.py and start filling out everything under '#settings'.
5. Save the file and just try running it with python to make sure everything works. `python Invitarr.py`
6. Install [PM2](https://pm2.keymetrics.io/docs/usage/quick-start/#installation)
7. `pm2 start Invitarr.py`
8. Lastly you can refer to this [Link](https://www.writebots.com/discord-bot-hosting/#Continuing_the_Process_Installing_a_Process_Manager) for even more detailed steps.
9. Enjoy! 

For other Os's refer to [this](https://www.writebots.com/discord-bot-hosting/#Self-Hosting).