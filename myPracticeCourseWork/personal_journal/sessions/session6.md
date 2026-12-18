[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md)

# Session 6

## Topics covered

- Using Docker Compose to deploy several containers from one YAML file.
- Comparing a locally built image with a pre-built Docker image.
- Mapping ports and mounting files into containers.
- Using environment variables for application settings.
- Looking at WordPress with MariaDB and a more complex load-balanced example.

## Personal Notes and research following this session

Session 5 covered running Docker containers individually. In this session the focus moved to Docker Compose, which allows several services to be defined in one configuration file.

The first examples use Apache, similar to last week, but the configuration is now kept in `docker-compose.yaml`. The next examples are more interesting because WordPress needs a database to work. The course uses MariaDB for this and includes WordPress CLI to help with the initial setup.

I also looked at the load-balancing example with three WordPress containers behind NGINX. This shows how a web application can be split into different services rather than running everything in one container. The NGINX container can distribute requests and handle HTTPS connections.

One thing worth noting from a cybersecurity perspective is that the lab configuration contains example passwords. Those are acceptable for a disposable lab but should not be committed as production credentials.

Research and lab resources:
- [Session 6 course notes](../../../sessions/session6/docs/sessionNotes.md)
- [Docker Compose lab examples](../../../sessions/session6/docker-compose-examples/README.md)
- [Docker Compose documentation](https://docs.docker.com/compose/)

## Exercises and results

### Exercise 6.1: Starting the Apache Compose example

I worked through the Compose example that starts Apache services using YAML rather than separate `docker run` commands.

```bash
docker compose up -d
docker compose ps
```

![Session 6 Apache build and start](../images/session6/6-1.png)

The terminal shows `docker compose build` finishing successfully, then `docker compose up -d` starting `apache-1` and `apache-2`. `docker compose ps` lists both containers running on host ports `8081` and `8082`. This demonstrates how several related services can be started with one command.

### Exercise 6.2: Using pre-built images and mounted files

The second Apache example uses a pre-built image and mounts a local directory into the web server. This means the web content can be changed without rebuilding the whole image.

The other difference is that an `.env` file can supply configuration values, such as the image version.

### Exercise 6.3: WordPress and MariaDB

I moved on to the example that connects WordPress to MariaDB. The Compose file describes the database, the WordPress application and the initial setup container.

![WordPress administration dashboard](../images/session6/6-3.png)

The WordPress dashboard loaded in the browser, so I could see the application running rather than just the containers listed in a terminal.

![WordPress container startup logs](../images/session6/6-3.1.png)

I also checked `docker compose logs -f wordpress1`. The logs show WordPress copying its files and the Apache process starting. There is a `ServerName` warning, but that is different from the web server failing to start.

The important part was seeing how the containers depend on each other. WordPress needs the database connection and a shared volume to keep its data.

### Exercise 6.4: Further Compose examples

The course also includes a more complex setup with multiple WordPress containers and an NGINX load balancer. I looked at how the Compose file defines the networks and how the web servers can share the application data.

![NGINX and three WordPress container logs](../images/session6/3-4.png)

This screenshot shows logs from `wordpress1`, `wordpress2`, `wordpress3` and `nginx` side by side. Requests appear in multiple WordPress logs, which fits the load-balanced design from the example.

I also have a Minecraft screenshot from the same day, where I entered a server address in the game client. It relates to trying an additional networked service, although this screenshot by itself does not prove that a Docker-hosted Minecraft server was running.

![Minecraft server address entered in the client](../images/session6/minecraft.png)

## Summary of learning

This session helped me understand why Docker Compose is useful once an application needs more than one container. Instead of starting everything manually, the services, ports, networks and volumes can be kept in YAML. The WordPress example made this easier to understand because I could see the relationship between the web server and its database. I also learned that more complex setups can use a load balancer, although they require more networking and configuration than the simple Apache example.
