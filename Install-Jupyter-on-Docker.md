Docker containers allow you to install your software on different packages which have abilities same as virtual machines but the most important point on Docker does not need to to be installed OS on it while for virtual machine you have to install OS on it. In this section you will see some important Docker's [commands](https://docs.docker.com/engine/reference/commandline/cli/) to download image and run container.

First command to see which container is working and second one shows history of all containers which were ran and exited:
```
docker ps
docker ps -a
```

By using first below command you can stop container and second one will remove container:
```
docker stop (Container ID)
docker rm (Container ID)
```

Below commands show images inside of docker which by using second command you can remove them:
```
docker image
docker image rmi (Container ID)
```

Now it is time to download an image and run it's container. In this example, you will see how to download and install jupyter container. Totally, Docker has very good [documentary](https://docs.docker.com) and [training](https://training.docker.com/self-paced-training), you can follow it but here I only show some important and briefly information.

1. Find your images by going to [Docker Hub](https://hub.docker.com) and search your image which I search for [Jupyter](https://hub.docker.com/r/jupyter/notebook/)<sub>(["The Jupyter Notebook is a web application that allows you to create and share documents that contain live code, equations, visualizations and explanatory text. Uses include: data cleaning and transformation, numerical simulation, statistical modeling, machine learning and much more"](http://jupyter.org))</sub>. 

2. Follow all commands in the image page but be careful about image that some of them are offered by Docker however others are offered by different users which is better selecting them depend on their stars because you do not know what other tools are installed on them.

3. That's all 👍. 

