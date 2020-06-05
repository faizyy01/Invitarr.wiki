1. Make a ENV file (bot.env) 
```
discord_bot_token=
PLEXUSER=
roleid=
PLEXPASS=
PLEX_SERVER_NAME=
Plex_LIBS=
Webhookurl=
```

2. `docker pull piratify/invitarr:latest`

3. `docker run -d --restart unless-stopped --name invitarr --env-file bot.env -d piratify/invitarr:latest`
