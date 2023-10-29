# Docker Images:

**Like a blueprints for containers.**

* Runtime Environment -> It helps to run a container
* Application Code -> Can contain code
* Any dependencies -> If that image have any dependencies
* Extra configuration (e.g. env variables) 
* commands -> put commands to run

**Images are made up from several "layers".**

**Layers:**
* Parent Image -> Already created images which can be found in Docker Hub.
* Source code
* Dependencies
* Run commands

**Dockerfile -> which contains every layer. Dockerfile exists inside any project which we want to add docker**

# Container

**Running instance of an image. Based on any image we can create a container. Container runs our application isolatedly. Suppose I create a container based on an image that container have everything which is required to run that application. So, that container can run freely. Then we can share that container to anyone, the user don't need to install any dependencies.**

# Dockerfile

**Dockerfile is a docker file which contains information about an Imgae. So, we can say that Dockerfile is the image. In this file we put multiple layer Every Docker container consist of one Dockerfile(image).**

-> Dockerfile

    # First Layer: setting an parent Image
    FROM node:18.16.0-alpine3.18
    
    # making API/app as a working dir
    WORKDIR /app
    
    # copying everything from API to API/app
    COPY . .
    
    # to write any command
    RUN npm install
    
    # exposing port to reach
    EXPOSE 3000
    
    # to run any command in runtime
    CMD [ "nodemon","index.js" ]

# .dockerignore

**If we want to ignore anything that we dont want to put inside docker container we can put that inside .dockerignore.**
















