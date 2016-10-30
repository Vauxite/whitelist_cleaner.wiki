# Welcome to the whitelist_cleaner wiki!

### Requirement:
* FTBU statistics.
### Cleaning:
* Players with less than 10 hours played.
* Players that has been offline for more than 10 days.

### How to use:

1. Copy whitelist.json (from your server directory) and MinecraftServer/world/stats to the same folder as the program.
1. Execute the clean_wl.py
1. Two files will be created.
2. deleted_players.json - containing all players that has been removed.
2. clean_whitelist.json - Contains a formated whitelist that can be copied into your server folder.
5. Copy the clean_whitelist.json into your server folder (rename if needed). 
6. From server console `/whitelist reload`