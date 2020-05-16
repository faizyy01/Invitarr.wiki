# Intro:
I will be going over how to setup this bot on your plex server. 
We will be using [PM2](https://pm2.keymetrics.io/docs/usage/quick-start/) to keep the bot running. 
This is obviously not the only way to get this running but it was what I used and found the easiest.
Alternatively you can check this link out [Ways to host discord bot](https://www.writebots.com/discord-bot-hosting/#Self-Hosting).

# Installation: (Linux)
1. Have Python and pip installed on your machine. 
2. Simply clone my Repo -> `git clone https://github.com/Sleepingpirates/Invitarr.git`
3. Run 'sudo pip install requirements.txt' 
4. Open up Invitarr.py and start filling out everything under '#settings'. [Check here for a more detailed guide](https://github.com/Sleepingpirates/Invitarr/wiki/Filling-out-settings)
5. Save the file and just try running it with python to make sure everything works. `python3 Invitarr.py`
6. Install [PM2](https://pm2.keymetrics.io/docs/usage/quick-start/#installation)

 Use this to install PM2 on Ubuntu- 

`sudo apt install nodejs`

`sudo apt install npm`

`sudo npm install pm2@latest -g`


7. `pm2 start Invitarr.py --interpreter python3`
8. `pm2 save`

9.. Lastly you can refer to this [Link](https://www.writebots.com/discord-bot-hosting/#Continuing_the_Process_Installing_a_Process_Manager) for even more detailed steps.
10. Enjoy! 

For other Os's refer to [this](https://www.writebots.com/discord-bot-hosting/#Self-Hosting).