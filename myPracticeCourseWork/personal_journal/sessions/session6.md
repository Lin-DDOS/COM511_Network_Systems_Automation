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
*What exercises did you complete. What results. Screen shots and notes*



## Summary of learning
*What did you learn through these exercises*
