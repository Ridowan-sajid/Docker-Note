# Docker-Note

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























