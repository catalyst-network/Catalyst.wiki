# Running Catalyst in a Docker Container 

## Step 1 - Install Docker 

## Step 2 - Pull the Catalyst Docker Image

Use the command `docker pull atlascity/catalyst` to get the docker image for Catalyst

## Step 3 - Create docker-compose file

Within a text editor (notepad, notepad++ etc) copy and past the following code and save as docker-compose.yml

```

version: "3"

services:
   
  db:
    image: mongo:3.2
    ports:
      - 27017:27017
  
  app:
    image: atlascity/catalyst
    stdin_open: true
    tty: true
    links:
      - db
    build: 
        context: .
        dockerfile: Dockerfile
    depends_on:
      - db
    command: /bin/bash
    ports:
      - 5000:80
      - 42076:42076
      - 42066:42066
      - 4001:4001
      - 5005:5005
    environment: 
      - db:27017
```

## Step 4 - Run the Docker Container

Use the command `docker-compose run --use-aliases --service-ports app`

This will begin a bash shell within the directory Catalyst

