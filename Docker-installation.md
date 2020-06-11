1. Make a ENV file (bot.env) 

```
PLEXUSER=
PLEXPASS=
PLEX_SERVER_NAME=
Plex_LIBS=
discord_bot_token=
roleid=
channelid=
autoremoveuser=True #Default is set to False. This enables database and auto-remove. 
```

2. `docker pull piratify/invitarr:latest`

3. `docker run -d --restart unless-stopped --name invitarr --env-file bot.env -v /path to config:/root/config piratify/invitarr:latest`
