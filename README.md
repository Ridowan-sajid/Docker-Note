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

# Docker commands:

* To create an image :
  
      docker build -t myapp .
  
    * -t=tag which gives us to write title/name
    * . = current dir (right now docker file is in cd)
* To see all the images:

      docker images
  
* To create a container based on an image:

      docker run --name myapp_c1 -p 3000:3000 -d myapp2

    * --name = to set the container name
    * myapp_c1 = container name
    * myapp2 = image name
    * -p = to set port
    * left 3000 = our device localhost port
    * right 3000 = container port
    * -d = detached
* To see running docker processes (can see container and used images):

      docker ps
  
* To see all docker processes (can see container and used images):

      docker ps -a
  
* To start docker container:

      docker start myapp_c1
  
* To stop docker container:

      docker stop myapp_c1
  
* To delete images:

      docker image rm myapp
      docker rmi image_id (alternat)

  * myapp = image name
  
* To delete images which is in use:

      docker image rm myapp -f

  * myapp = image name
  * -f = force (myapp will be deleted with used container)

* To delete Container:

      docker container rm myapp_c2

  * myapp_c2 = container name
 
* To delete multiple Container:

      docker container rm myapp_c1 myapp_c2

* To delete all Container and all images:

      docker system prune -a

* To create versioning on images:

      docker build -t myapp:v1 .

  * it will create an image with a tag(version) v1

* To create a container based on a specific version of image:

      docker run --name myapp_c1 -p 3000:3000 -d myapp2:v1


# Layer Caching:

**First of all, We can't edit any image(until volume came into the picture). Everytime we need to create a new one. Suppose, We create an image based on an application later we changed something on that application, now we have to create a new image. suppose our application is based on nodejs version 17. So, for first time when we created an image we downloaded the nodejs version 17. Again for 2nd time when we created updated image we need to again download the nodejs version 17. So, We can efficiently write something like if already something is loaded and no need to update we can use the previous loaded one and it is called caching.**

**Here is the updated image which we created before for better caching**


        # First Layer: setting an parent Image
        FROM node:17-alpine
        
        # making API/app as a working dir
        WORKDIR /app
        
        COPY package.json .
        
        # to write any command
        RUN npm install
        
        # copying everything from API to API/app
        COPY . .
        
        # exposing port to reach
        EXPOSE 3000
        
        # to run any command in runtime
        CMD [ "node","index.js" ]

**This first four layer will be cached because first layer will download the node version which is already loaded. 2nd layer is also same. In third layer we copied package.json to WORKDIR(/app). Because in fourth layer we used "run npm install" so, for download all necessary file we need to know about package.json. thats why we are copying only one file so that we necessary file don't need to download for second time.**

# Volume

**Volume is something which help us to map between host(main application) and container. In docker, images are read only but with the help volume we can change in container(not image). That means now if we change anything in main application and use volume then main application's evry chages will be mapped into container. That's a relief, now we don't need to create images for multiple time.**

**To run docker with volume:**

    docker run --name myapp_c2_v -p 3000:3000 -v D:\Docker\api\:/app myapp:nodemon2
    
  * -v = volume
  * D:\Docker\api\ = api file path


**To run docker with multiple volume(2nd volume is for a specific file so that volume don't map that file ex: in main app suppose we delete node_module, for mapping volume will delete it from the container. With that second volume(anonymous volume) we are saying to container that, use your own downloaded node_modules no need to map from host computer):**

     docker run --name myapp_c2_v -p 3000:3000 -v D:\Docker\api\:/app -v /app/node_modules          myapp:nodemon2

  * /app/node_modules = node_modules will be not mapped


**From now if you change something in application it will be reflected inside the container too.**

**N:B: For nodejs application need to install nodemon first**

* **Here is an example of updated image with installing process of nodemon:**

        # First Layer: setting an parent Image
        FROM node:17-alpine
        
        RUN npm install -g nodemon
        
        # making API/app as a working dir
        WORKDIR /app
        
        COPY package.json .
        
        # to write any command
        RUN npm install
        
        # copying everything from API to API/app
        COPY . .
        
        # exposing port to reach
        EXPOSE 3000
        
        # to run any command in runtime
        CMD [ "npm","run","dev" ]
    

# Compose

**For compose now we don't need to write any command. we don't need to create an image and any container. Behind the scene Docker Compose will create both at the same time.**


**Another pros is in bigger project we may required frontend, backend, and database connection etc. These three things are individual. So, we need to create three container and need to maintain them at the same time and also we need to create a connection between three of them which is pain. To solve this issue docker compose comes into the picture. In docker compose we will have only one compose file where we will put all of the container's command. Then if we run that compose all the container's command will run at the same time, no need to manage individually. Easy peasy.**

**For creating docker compose: We need to create a file at root path named 🐔 docker-compose.yml 🐔. Picture is given below.**

**To run docker compose:**

    docker compose up
    
**To stop docker compose:**

    docker compose down

**To remove cache from docker:**

    docker system prune -a --volumes

**Inside docker-compose.yaml:**

    version: "3.8"
    services:
      api:
        build: ./api
        container_name: api_c
        ports:
          - "3000:3000"
        volumes:
          - ./api:/app
          - /app/node_modules
    # version :"3.8" is docker compose version not docker version
    # api = service name (services are containers)
    # build = path of the Dockerfile
    # rest u can understand.

# Add FrontEnd and BackEnd in docker compose:

**FrontEnd Dockerfile:**

    # First Layer: setting an parent Image
    FROM node:17-alpine
    
    RUN npm install -g nodemon
    
    # making API/app as a working dir
    WORKDIR /app
    
    COPY package.json .
    
    # This line only added for use compose. For giving the permission.
    RUN chown -R node:node node_modules
    
    # to write any command
    RUN npm install
    
    # copying everything from api to api/app
    COPY . .
    
    # exposing port to reach
    EXPOSE 4000
    
    # to run any command in runtime
    CMD [ "npm","run","dev" ]

**Backend Dockerfile:**

    FROM node:17-alpine
    
    WORKDIR /app
    
    COPY package.json .
    
    #RUN chown -R node:node node_modules
    
    RUN npm install
    
    COPY . .
    
    EXPOSE 4040
    
    CMD ["npm", "run", "dev"]


**in root folder docker-compose.yaml**

    version: "3.8"
    services:
      api:
        build: ./api
        container_name: api_c3
        ports:
          - "4000:4000"
        volumes:
          - ./api:/app
          - /app/node_modules
      blogapp:
        build: ./app/blogApp
        container_name: app_c2
        ports:
          - "4040:4040"
        volumes:
          - ./app/blogApp:/app
          - /app/node_modules
        stdin_open: true
        
    # api = service name (services are containers)
    # build = path of the Dockerfile
    # rest u can understand.
    # stdin_open = true means running compose will not close defaultly in cmd(opposite of -d)




# Let's add Docker in a mern application:

**index.js**

    const express = require("express");
    const cors = require("cors");
    const mongoose = require("mongoose");
    
    const app = express();
    app.use(cors());
    app.use(express.json());
    
    //Database Connection with Mongose
    mongoose
      .connect("mongodb://root:Admin12345@mongo:27017/School?authSource=admin") //root is username, Admin12345 is password and School is database name, authSource is an suthenticated way
      .then(() => console.log("Connected to mongo"))
      .catch((err) => console.log(err));
    
    const Student = mongoose.model("Student", { name: String, phone: String });
    
    app.post("/api/students", async (req, res) => {
      const student = new Student({ name: req.body.name, phone: req.body.phone });
      const r = await student.save();
      return res.status(201).json(r);
    });
    
    app.get("/api/students", async (req, res) => {
      const result = await Student.find();
      return res.status(200).json(result);
    });
    
    app.delete("/api/students/:id", async (req, res) => {
      const result = await Student.deleteOne({ _id: req.params.id });
      return res.status(200).json(result);
    });
    
    app.get("/", async (req, res) => {
      res.status(200).json({
        data: "Welcome to our website",
        message: "Successfull",
      });
    });
    
    app.listen(4000, () => {
      console.log("Listening to port 4000");
    });



**docker-compose.yaml**

    version: "3.8"
    services:
      api:
        build: ./api
        image: ridowan/apiapp
        container_name: api_c3
        ports:
          - "4000:4000"
        volumes:
          - ./api:/app
          - /app/node_modules
      blogapp:
        build: ./app/blogApp
        image: ridowan/blogapp
        container_name: app_c2
        ports:
          - "4040:4040"
        volumes:
          - ./app/blogApp:/app
          - /app/node_modules
        stdin_open: true
        depends_on:
          - mongo
    
      mongo:
        image: mongo
        restart: always
        ports:
          - "27017:27017"
        container_name: mongo-container
        environment:
          MONGO_INITDB_ROOT_USERNAME: root
          MONGO_INITDB_ROOT_PASSWORD: Admin12345
          MONGO_INITDB_DATABASE: School
        volumes:
          - mongo-db:/data/db
    volumes:
      mongo-db:

    # depends_on = blogapp is depended on mongo. So, if somehow blogapp started first it wouldn't find any database thats why we used depends_on. So, that blogapp will start after mongo.
    # restart: always  => if it's not find any connection it will restart again and again until find the connection
    #    environment:
    #      MONGO_INITDB_ROOT_USERNAME: root
    #      MONGO_INITDB_ROOT_PASSWORD: Admin12345
    #      MONGO_INITDB_DATABASE: School
    # without these mongo wouldn't able to connect
    
    #     volumes:
    #       - mongo-db:/data/db
    # volumes:
    #   mongo-db:
    # So, when we created a compose we may store so many data inside database, If we delete those container and re create again it wouldn't find any data bcz we are not copying any database file. Now, volume help us to do this (- mongo-db:/data/db) all the data will store in data/db. After re create it will check into this folder for already ctreated data.

**N:B: To add mongodb we don't need to create mongodb image we add it through docker-compose.yaml file. We will write required mongodb connection code inside docker-compose file.**

# Error:

**So, I face with three major error in this learning phase.**

* In docker compose it showing that I don't have express module:
   * I solve it by adding(this error is appearing because node have no permission to access node_module. So we give the permission):
     
            RUN chown -R node:node node_modules
     
* In docker compose vite react is working fine but not found in browser. So I need to set a host:true inside vite.config.js file also I set port 4040 to use in docker.

        export default defineConfig({
          plugins: [react()],
          server: {
            host: true,
            port: 4040,
          },
        });

* In vite react volume is added but if I change anything in file it's not reflecting changes in docker compose though express js is working fine this way. Couldn't able to solve this problem.

* When I try to add mongodb it's occuring an error which is mongoose is not installed (this type).

  to solve this error I run a command: docker-compose up --build



* In python I had to set db instead of localhost as host in database setting:
  






