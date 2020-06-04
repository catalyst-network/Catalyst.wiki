# Running Catalyst in a Docker Container 

## Step 1 - Install Docker 

Follow the instructions found here [Docker Intalation](https://runnable.com/docker/getting-started/) to install docker onto your computer. 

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

## Step 5 - Node Configurations 

### Step 5A - create .catalyst folder 

Use the command `cd Catalyst.Node.POA.CE` then use the command `dotnet run`

This will then run the project creating the .catalyst folder, it will also ask you to set your passwords this is not necessary at this point. Press `ctrl + c` on your keyboard to exit this process. 

### Step 5B - Adding the Self Signed Certificate

Use the command 'cd ../../../root/.catalyst'

Within this folder use these commands in order: 

1) `openssl genrsa 2048 > private.pem`

2) `openssl req -x509 -new -key private.pem -out public.pem` 

NOTE: at this stage you will be required to input information, one of the fields must not be blank e.g. the first question asks for your country code for this input a two letter code for your country of residence. All other fields can be answered with `.`

3) `openssl pkcs12 -export -in public.pem -inkey private.pem -out mycert.pfx`

NOTE: At this stage you will be asked to create a password. Ensure that you know this password as it will be needed in the next step. 

### Step 5C - Getting your public key

Use the command `cd ../../Catalyst/src/Catalyst.Node.POA.CE` and then `dotnet run`. You will be asked to create two passwords, one for the node and one for IPFS, create and remember these two passwords. You will then be asked to provide the password for your Self Signed Certificate from step 5B. The node will begin running. 





