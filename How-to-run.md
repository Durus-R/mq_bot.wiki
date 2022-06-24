
## How to create a token
- Go to <a href="https://discord.com/developers/applications">https://discord.com/developers/applications
- Create a new application here or go to an existing one
- Go to "Bot" and click on "Create Bot" (if you haven't created one yet)
- Go to "Token" and click on "Reveal Token", or create a new token.
- If the bot has not been used for a long time, you need to create a new token.
- Note the token.

Of course you can also use an existing token.

## Create a config.py
Only with not using Docker, run `echo DISCORD_TOKEN="Your-token" > config.py`

You can also use the Environment-Variable `DISCORD_TOKEN`
## Install dependencies
Run `pip install -r requirements.txt` (on UNIX use pip3)

## Starting
For starting run `python3 main.py` in the src directory.

## How to run in a Docker container

Build it via `docker build -t my-image ./docker/` 

Run it via `docker run -v /PATH_TO_AN_DATABASE:/DB -e DISCORD_TOKEN="Your-Token" -d my-image`
`/PATH_TO_AN_DATABASE` must contain a (at least empty) database.sqlite file.
Otherwise, your database will not persist after updating the container.

Alternative, place it in the root of this repo and build it yourself with removing line 1 
in .dockerignore .