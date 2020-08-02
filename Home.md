# A customizable discord bot for Powered By The Apocalypse Games

-Primary functions
1) Dice roller that automatically applies relevant bonuses and penalties
2) Integrate moves, stats, and resources from a google sheet

## Getting Help
Join my Dev Channel on Discord for help setting up and using the bot 

https://discord.gg/NqPrvJ

## Adding the Bot to a Server
https://discord.com/api/oauth2/authorize?client_id=655109520577527821&permissions=2048&scope=bot

## Compatible Sheets
To use the bot for a game, make a copy of one of the compatible sheets, add your players and the Discord Bot as editors.

HomeBrew World https://docs.google.com/spreadsheets/d/1JOmnd9jvw4CV24f7zMvfI1otPNNT-UvKExzCYqHPgaY/

## How To Register A Game
After adding the bot to your channel, share the Google Sheet with the bot either by allowing anyone with the link to edit, or specifically sharing it with _discordbotserviceaccount@homebrewworld-1592647481774.iam.gserviceaccount.com_

After share permissions are setup, copy and paste the URL of your google sheet into the chat.

Resources and Stats are always retreived from the sheet. All other information (moves, discord name assignments, etc) is stored in the bot, any changes to the values in the sheet will not be reflected until the game is re-registered.

## Debug Mode
add debug to the end of the URL to launch the sheet reader in debug mode. This makes the loader much slower, but prints to the chat everything that gets loaded. This is primarily for users trying to modify a the notes that determine how the bot loads the google sheet, to verify that everything is loading correctly
