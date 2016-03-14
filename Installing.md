## Requirements
The only requirement for the bot is that you have a python 3.* version installed and added to your PATH. All other dependencies are included in the software structure. 

## Configuration files
To install the bot extract the files to a desired location on your computer and edit the configuration files.

### config.py
This is the global configuration files with most of your settings. In this file you must specify your target channel and your bots username. All other settings in this file are optional and are self-describing. 

### password.py
This file only contains the oauth token for your bot. To obtain a token you need to visit [Twitch Password Generator](https://twitchapps.com/tmi/) and login with your bot account. once you have obtained your token place it in the `password.py` file.