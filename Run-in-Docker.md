# How to run in a Docker container

Build it via `docker build -t my-image ./docker/` in the 

Run it via `docker run -v /path/to/your/token-folder/:/APP/SECRET -d my-image`
/path/to/your/token-folder/ must contain the config.py file.

Alternative, place it in the root of this repo and build it yourself with removing line 1 
in .dockerignore .