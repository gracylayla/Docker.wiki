Networking is very important and essential for Docker containers. This is because it is highly used in servers, ISPs, and in data centers. Let us learn some of the commands which can be used for the purpose of networking in the Docker.
You might need to find the interface of the [Docker](https://mindmajix.com/docker-interview-questions). By default, the Docker has an interface named “docker0” which can be used for connection to the outside world. By default, the IP address “172.17.42.1/16” will be assigned to this interface, and this will act as the subnet of all the IP address which are running.
Consider the command given below:

![](https://mindmajix.com/docs/images/1(4).png)

After executing the above command in my system, I get the following as the output:

![](https://mindmajix.com/docs/images/2(4).png)

The command is used to tell us more about the bridge interface for “docker0” and know the containers which are connected to it. The command should be run inside the terminal, or inside the shell where the Docker has been installed.
It is also good for one to know the IP address of their Docker container. We should begin by starting a new container, which can be done by use of a command similar to the one given below:

![](https://mindmajix.com/docs/images/3(4).png)

In case you already have a running container, you skip running the above command. So as to get the IP address of the container which is currently running, we can use the command “ip a” as shown below:

![](https://mindmajix.com/docs/images/4(4).png)

This command will give you all of the details necessary to be known about the bridge interface:

![](https://mindmajix.com/docs/images/5(4).png)

It is good for us to expose the port which has been configured in the Dockerfile of our container to the high port. In this case, we use the “-P” flag. The random port of the Docker container will then be opened to the port which is defined by the Dockerfile. An example is given in the following example:

![](https://mindmajix.com/docs/images/6(4).png)

The port of the container will be mapped to port number 80, as the Dockerfile of the httpd defines this. The curl command can be used for the purpose of checking this as shown below:

![](https://mindmajix.com/docs/images/8(4).png)

If it is working effectively on your system, you will be informed of this as shown below:

![](https://mindmajix.com/docs/images/9(3).png)

The output shows that the configuration was successful.

We might also need to perform the mapping in a specific manner in which we will map to a specific port. In this case, the port should be defined by use of the “-p” flag. This is shown in the command given below:

![](https://mindmajix.com/docs/images/10(3).png)

With the above command, the port number 8080 will be mapped to the port number 80.
If you get a message that it works, then you are set.

For our containers to be assigned a custom IP address, a new bridge interface needs to be created. We will create one and give it the name “bridge0.” We will then assign it an IP address. Consider the following sequence of commands:

![](https://mindmajix.com/docs/images/13(1).png)

Just write and then execute the commands given above. We will have created the Docker Bridge, and also have assigned an IP address to it. The next step involves informing the Docker daemon about the same. This can be done by use of the following commands:

![](https://mindmajix.com/docs/images/14(1).png)

Once you have executed the above commands, you should get output such as the one given below:

![](https://mindmajix.com/docs/images/15(1).png)

It is also possible for us to link one image to another. In this case, we use the “ -flag.” First, we should use the “-name” flag,  so as to make it easy for us to denote the image. we can then link the image “images/myapp” and the image “database.” The resulting image will be named “finalimage. Just type the command correctly and then execute it. It will then run and then complete. You will have joined the two images into a unit image named “finalimage.”