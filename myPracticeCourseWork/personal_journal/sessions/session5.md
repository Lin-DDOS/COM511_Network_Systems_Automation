[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 5

## Topics covered
*What topics were covered in this session*
- Docker images and containers.
- creating a Docker image using Dockerfile.
- installing and running Apach2 on Ubuntu 22.04.
- running multiple Docker containers on different host port.
- checking container status using docker PS.
- inspecting network interfaces and routing rables inside a container.
- testing network connectivity using ping.


## Personal Notes and research following this session
*Which class sessions and personal research refers to technology in this proposal. Link to examples.*
During this session I learned how Docker can be used to run applications in separate containers. Ubuntu 22.04 us used as the base image.


## Exercises and results
*What exercises did you complete. What results. Screen shots and notes*
### Exercise 5.1: Preparing the Ubuntu and Apache environment

I first worked with the Ubuntu environment and updated the available packages before testing Apache.

![Updating packages](../images/session5/aptUpdate.png)

![Starting Apache](../images/session5/apacheStart.png)

This helped me understand the installation steps before moving them into a Dockerfile.

### Exercise 5.2: Creating and running a Docker image

The next stage was to use a Dockerfile to define the Apache container and then build and run it.

![Dockerfile](../images/session5/dockerFile.png)

![Dockerfile and running the container](../images/session5/dockerFile%26Run.png)

![Docker run](../images/session5/DockerRUN.png)

Using a Dockerfile makes more sense than manually repeating the same setup, because the image can be built again from the file.

### Exercise 5.3: Checking and managing the containers

I used Docker commands to check the running containers, access a container terminal and stop it when finished.

```bash
docker ps
docker exec -it <container-name> bash
docker stop <container-name>
```

![Docker container status](../images/session5/dockerPS.png)

![Docker exec](../images/session5/dockerEXEC.png)

![Stopping a container](../images/session5/dockerStop.png)

I also worked with more than one Apache container so that the web servers could be reached through different mapped ports.

![Two Apache containers](../images/session5/docker2Apache.png)

### Exercise 5.4: Testing container networking

Finally, I checked the network interfaces, routing information and connectivity inside the containers.

![Container network interface](../images/session5/ifconfig.png)

![Second network interface view](../images/session5/ifconfig2.png)

![Container routing table](../images/session5/route.png)

![Ping connectivity test](../images/session5/ping.png)

These screenshots helped me connect Docker networking to the IP addressing and routing topics covered earlier in the module.

## Summary of learning

I learned how to build and run a Docker image and manage containers from the terminal. The main difference I noticed from Vagrant was how quickly containers can be created and started. I also learned that containers still need networking to communicate with each other and the host. This session prepared me for using Docker Compose to run several services together in Session 6.

