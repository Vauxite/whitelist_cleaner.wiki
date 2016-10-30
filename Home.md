Welcome to the whitelist_cleaner wiki!

This program require the statistics from ftbu. They can be find inside your world folder.
Default settings remove anyone with less than 10h played or last seen was 10 days ago.


How to use:

1. Copy whitelist.json (from your server directory) and <world>/stats to the same folder as the program.
1. Execute the clean_wl.py
1. Two files will be created.
2. deleted_players.json - containing all players that has been removed.
2. clean_whitelist.json - Contains a formated whitelist that can be copied into your server folder.
5. Copy the clean_whitelist.json into your server folder (rename if needed). 
6. From server console `/whitelist reload`