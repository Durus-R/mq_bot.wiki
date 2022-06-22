
## How to create a token
- Go to <a href="https://discord.com/developers/applications">https://discord.com/developers/applications
- Create a new application here or go to an existing one
- Go to "Bot" and click on "Create Bot" (if you haven't created one yet)
- Go to "Token" and click on "Reveal Token", or create a new token.
- If the bot has not been used for a long time, you need to create a new token.
- `under construction`

Of course you can also use an existing token.

## Run in docker
Refer to https://github.com/mainquestministries/mq_bot/wiki/Run-in-Docker
## Install dependencies
Run `pip install -r requirements.txt` (on UNIX use pip3)

## Starting
For starting run `python3 main.py` in the src directory.

## How to run in a Docker container

Build it via `docker build -t my-image ./docker/` in the 

Run it via `docker run -v /path/to/your/token-folder/:/APP/SECRET -d my-image`
/path/to/your/token-folder/ must contain the config.py file.

Alternative, place it in the root of this repo and build it yourself with removing line 1 
in .dockerignore .