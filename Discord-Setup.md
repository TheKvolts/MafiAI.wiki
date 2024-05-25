# Deployment
1. Create a new bot on Discord Developer Portal
2. Configure credentials: 
    - Bot token:
      - Enter the app page for the bot from [My Applications](https://discord.com/developers/applications)
      - Go to Bot, reset token, and copy it
      - Paste it in the `.env` file: `DISCORD_BOT_TOKEN={token}`
    - OpenAI API key:
      - Go to [OpenAI Playground](https://platform.openai.com/api-keys), create an API key, and copy it
      - Paste it in the `.env` file: `OPENAI_API_KEY={key}`
3. Invite the bot to your server with administrator permission and top role:
    - Go to OAuth2 and select 'bot' under 'scopes', 
    - Select 'Administrator' under 'Bot Permissions'
    - Copy the link and paste it in a browser to confirm the invitation
    - Go to Server Settings - Roles and make sure the bot's role (the bot's name by default) is at the top: if not, drag it to the top
4. Run commands in Makefile on a local or remote machine to start the bot server:
    - `make all`
5. Use the commands to play mafia with other members in the server (keep the bot server running)
