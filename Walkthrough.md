## Quick walkthrough:

1. [Channel] Each player sends `m!join` to join the game
2. [Channel] Send `m!set <role> <number>` for each role (e.g. ‘m!set villager 3’). Available roles: villager, mafia, doctor, paritycop, normalcop. The sum of all roles should be equal to the number of players.
3. [Channel] Send `m!context` to set the context (e.g. ‘20th century Europe’)
4. [Channel] Send `m!start` to start the game
5. [DM] Respond to the bot’s dm to customize your own character