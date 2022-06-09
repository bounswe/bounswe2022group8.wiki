<img src="https://thingsolver.com/wp-content/uploads/docker-cover.png" width="450">    

# What is Docker ?

* Docker is a tool that is used to automate the deployment of applications in lightweight containers so that applications can work efficiently in different environments.

# Terminology

* _Container_: A software package that consists of all the dependencies required to run an application.

<img src="https://docs.microsoft.com/tr-tr/dotnet/architecture/microservices/container-docker-introduction/media/docker-containers-images-registries/taxonomy-of-docker-terms-and-concepts.png" width="450">    


![image](https://user-images.githubusercontent.com/71488784/168100379-cfb8791c-e892-4728-96c3-b42474ce60c8.png)


# Research / Useful Links

* [What Is Docker? | What Is Docker And How It Works? | Docker Tutorial For Beginners | Simplilearn](https://www.youtube.com/watch?v=rOTqprHv1YE): Answers question like: What is the difference between Docker and VM? How does Docker work? What are the components of Docker? 
* [Learn Docker in 7 Easy Steps (Video)](https://www.youtube.com/watch?v=gAkwW2tuIqE) : Quickly covers the basics. Good start but would need a more detailed tutorial to follow along.
* [Docker vs Python virtualenv](https://stackoverflow.com/questions/50974960/whats-the-difference-between-docker-and-python-virtualenv) : Points out the differences between Docker and virtual environments.
* [How to Write a Dockerfile](https://hub.qovery.com/guides/tutorial/how-to-write-a-dockerfile/)

# Basics
* Dockerfile: Dockerfile is a text document that can be used as a blueprint for building a docker image.
* Docker Image: A file that is used to execute code in a Docker container.
* Docker container: A container is a standard unit of software that packages up code and all its dependencies so the application runs quickly and reliably from one computing environment to another. 

![docker](https://user-images.githubusercontent.com/44376034/172819141-4aa6c07e-7224-4998-9128-131db9679313.png)

# How to Dockerize An Application?
* First thing to do in order to dockerize your application is to create a [Dockerfile](https://docs.docker.com/engine/reference/builder/) within your workspace. Content of an example Dockerfile can be found below:
```dockerfile
# init a base image
FROM python:3
# define the present working directory in the virtual machine
WORKDIR /usr/src/app  
# copy the code into the working directory
COPY . . 
# Install the required packages
RUN pip install --no-cache-dir -r requirements.txt
# Expose a port so that service in the container is accessible from anywhere
EXPOSE 80
# define the command to start the container
CMD ["python", "app.py"]
```
* Layers of a Dockerfile:
   * Add a ```.dockerignore``` file to ignore some of the files/folders like ```env```, ```.git``` and cache folders.
   * First line you'll add in your Dockerfile is ```FROM```. It will pull an already existing image from [Docker Hub](https://hub.docker.com/). You should most of the time use an image that fits your application language (Node, Python, Java, etc.) so that you don't have to install everything from scratch, but you can go a step backward and begin with a simple Linux image. Syntax of this layer should be: ```FROM <image_name>:<image_version>```
   * Using ```WORKDIR``` set up a working directory for your project in the container.
   * Now you have defined your base image and your working directory, it's time to add your code in. ```COPY``` works like ```cp``` Linux command. First argument is the source and second one is the destination.
   * Install the required packages by running ```RUN pip install --no-cache-dir -r requirements.txt```.
   * If your app needs to be reached from outside the container, you have to open its listening port. ```EXPOSE``` is made for this.
   * The last thing to do is to specify how to execute it. Add the ```CMD``` line with the same command with all the arguments you use locally to launch your application. It must be in the format of ```CMD [ "<command>", "<argument_1>", "<argument_2>" ]```.

* After writing a proper Dockerfile, you have to build the image. You can use the command below to do so. You can use ```-t``` or ```--tag``` to give a tag to your image:
```
docker build -t <new-image-name>:<image-tag> .
```

* After creating your image, run the container using the command below:
```
docker run -p 8080:80 -d <image-name>  
```
   * ```-d``` flag causes Docker to start the container in "detached" mod, meaning that it works in the background and doesn't block the terminal.
   * By default, when you create or run a container using docker create or docker run, it does not publish any of its ports to the outside world. To make a port available to services outside of Docker, or to Docker containers which are not connected to the container’s network, use the ```--publish``` or ```-p``` flag. This creates a firewall rule which maps a container port to a port on the Docker host to the outside world. 
   * ```-p 8080:80 ``` - Map TCP port 80 in the container to port 8080 on the Docker host.