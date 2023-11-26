# Credits
idontseeit - Person that caused me to write this, has also written v1 of this guide and I used it as a base. Check the craig discord. 
# Note
This guide **expects** you to have knowladge of using linux, I'm writing this partially for myself. But also sharing it for people to use on their own. This guide also presumes you are using root for less of a pain in the ass, and **NO** webserver installed yet (Or have nginx installed). This is no-where the best way to setup Craig. But it's what worked for me. I can't hold your hand either, sorry.
# Prerequisites
- FQDN (`rec-download.<yourdomain>.com`)
- VPS
- Ubuntu 22.04 (You can try other Debian based OS's, but this guide was written for Ubuntu 22.04 (WSL2))

# Installation/Configuration
1.  `mkdir cmkdir /opt/voice-recording/ && cd /opt/voice-recording/`
2. `apt update && sudo apt upgrade`
3.  `apt-get install opus-tools build-essential vorbis-tools ffmpeg flac fdkaac zip unzip postgresql redis-server snapd imagemagick nginx`
4.  https://github.com/nvm-sh/nvm/#install--update-script
5.  `nvm install 18` - `nvm use 18`
6.  `npm install -g  yarn`
7.  [Create discord bot](https://discord.com/developers/applications)
    -   bot token
    -   app ID
    -   client ID
    -   client secret
8.  `git clone https://github.com/CraigChat/craig.git --recurse-submodules`
9.  `cd craig`
10.  Copy `.env.example` files as `.env`
     -   `cp .env.example .env`
     - Edit the `.env` file and provide the data it needs 
         - `nano .env`
         - `DISCORD_BOT_TOKEN` - Put your bot token here
         - `DISCORD_APP_ID` - The client id (Or application ID) of your bot
         - `DEVELOPMENT_GUILD_ID` - Development guild when programming (Instant deploy slash command)
         - `DATABASE_URL` - A PostgreSQL string for your PostgreSQL Database
     -   `cp apps/dashboard/.env.example apps/dashboard/.env`
     - Edit the `.env` file for the dashboard
         - `nano apps/dashboard/.env`
         - `CLIENT_ID` - Application ID of your bot
         - `CLIENT_SECRET` - Client secret (OAauth Page on Discord) of your bot.
           - Additionally, go into your Discord bot page, and add `https://<your_domain>/api/login` as a allowed redirect. 
     - `cp apps/download/.env.example apps/download/.env`
     - Edit the `.env` for the download page (`nano apps/download/.env`)
       - Set `API_PORT` to `5029`
       - We're gonna be using nginx for a reverse proxy to the download system, set `TRUST_PROXY` to `true`
11.  Copy `_default.js` files as `default.js`
     -   `cp apps/bot/config/_default.js apps/bot/config/default.js`
     -  Edit the `default.js` (`nano apps/bot/config/default.js`)
        - `dexare.token` - Use your bot token here
        - `dexare.applicationID` - Client/Application ID here
        - `dexare.elevated` - Add your own user id there. 
        - `dexare.craig.downloadDomain` - Change this to the domain of the downlomads dashboard (with https)
        - For now, `dexare.craig.webapp.on` will be set to `false`. Unless you want to setup the webapp with the API or if I decide to document how to set that up.
     -   `cp apps/tasks/config/_default.js apps/tasks/config/default.js`
     - Edit the `default.js` (`nano apps/tasks/config/default.js`)
       - Add the following to the file:
         ```
         microsoft: {
           clientId: '',
           clientSecret: '', 
           redirect: ''
         },
         ```
12.  Install dependencies with `yarn`
13.  Run `yarn run prisma:generate && yarn run prisma:deploy` (Yes, postgresql needs to be online and connectable) 
14.  Run build step with `yarn build`
15.  Cook with `cd scripts && sh buildCook.sh`
16. Go back 1 folder (`cd ../`)
17. Run `yarn run sync:dev` (To deploy the slash commands globally, use `sync` instead. Do note that this takes up to an hour to sync up on Discord's API)
18. Install `pm2` (`yarn global add pm2`)
19. Install `certbot` (`snap install certbot --classic`)
20. Request a certificate for the downloads and dashboard (Make sure port 80 & 443 are reachable)
    - `certbot certonly -d <your download fqdn here> --nginx` (`certbot certonly -d dl.stefanocoding.me --nginx`)
    - `certbot certonly -d <your dashboard fqdn here> --nginx` (`certbot certonly -d voice-dash.stefanocoding.me --nginx`)
21.  Start each app with `pm2 start ecosystem.config.js`
   -   `cd apps/bot/ && pm2 start ecosystem.config.js && cd ../../`
   -   `cd apps/dashboard/ && pm2 start ecosystem.config.js && cd ../../`
   -   `cd apps/download/ && pm2 start ecosystem.config.js && cd ../../`
   -   `cd apps/tasks/ && pm2 start ecosystem.config.js && cd ../../`
22. Now you can monitor all processes with `pm2 monit`
23. Create an NGINX config that reverse proxy's onto `127.0.0.1:5029` for the downloads and `127.0.0.1:3000` for the dashboard with their respective https configuration.