[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 7

## Topics covered

- Deploying OpenNMS using Docker Compose.
- Monitoring devices, services and network reachability.
- Understanding the role of SNMP and OpenNMS Minions.
- Looking at node discovery and monitoring configuration.
- Using Ansible Semaphore UI to manage automation tasks from a browser.

## Personal Notes and research following this session

This session built on Docker Compose from Session 6, but instead of hosting a website, the containers were used to run infrastructure management tools.

The first tool was OpenNMS. Its purpose is to monitor network devices and services so that administrators can see when something is unavailable or having problems. The course example also uses a Minion, which can collect monitoring information on behalf of OpenNMS.

I looked at how monitoring is more useful than simply checking whether a machine responds to ping. SNMP can provide extra information from a supported device, although it needs to be configured and secured correctly.

The second part was Semaphore UI. This provides a web interface for Ansible, making it possible to organise repositories, inventories and tasks without running every playbook manually in the terminal. It is useful if several administrators need to use the same automation scripts and keep a record of the runs.

Research and lab resources:
- [Session 7 course notes](../../../sessions/session7/docs/sessionNotes.md)
- [OpenNMS lab](../../../sessions/session7/docker-compose-examples/example7-1/README.md)
- [Semaphore lab](../../../sessions/session7/docker-compose-examples/example7-2/README.md)
- [OpenNMS documentation](https://docs.opennms.com/)
- [Semaphore UI documentation](https://docs.semaphoreui.com/)

## Exercises and results

### Exercise 7.1: Starting OpenNMS

I used the provided Docker Compose example to start the OpenNMS environment and its supporting containers.

```bash
docker compose up -d
```

![OpenNMS Compose startup](../images/session7/7-1/dockerup.png)

Once the services were running, I opened the OpenNMS web interface and looked at the monitoring dashboard.

![OpenNMS interface](../images/session7/7-1/openms.png)

![Default OpenNMS view](../images/session7/7-1/default.png)

### Exercise 7.2: Monitoring nodes and checking connectivity

The next part of the lab involved looking at discovered nodes and the Minion component.

![OpenNMS nodes](../images/session7/7-1/nodes.png)

![OpenNMS Minion](../images/session7/7-1/minion.png)

I used ping and configuration checks to investigate communication with the monitoring components. The exercise also introduces SNMP, which can provide more detail than a simple reachability test.

![Minion ping test](../images/session7/7-1/minionPing.png)

![Ping and SNMP testing](../images/session7/7-1/pingNetsnmp.png)

![Monitoring configuration](../images/session7/7-1/showconfig.png)

The main point of this exercise was to understand how a monitoring system identifies devices and checks whether services are reachable.

After the tests, I recorded the shutdown of the Compose environment.

![Stopping the OpenNMS containers](../images/session7/7-1/dockerDown.png)

### Exercise 7.3: Using Ansible Semaphore UI

For the second part of the session, I worked with the Semaphore example. The course supplies a Compose environment and example Ansible projects that can be managed through the web interface.

![Semaphore UI](../images/session7/7-2/sempahore.png)

The example connects tasks with an inventory and playbook, allowing Ansible automation to be launched and its output viewed from the browser.

![Semaphore task templates and statuses](../images/session7/7-2/sempahoreTask.png)

The screenshot shows five task templates, including Apache install and uninstall tasks, each with a green **Success** status. This was useful because the web UI gives a record of which tasks have been run, rather than relying only on terminal history.

## Summary of learning

I learned how Docker Compose can be used for network management tools, not just web applications. OpenNMS showed me the monitoring side of infrastructure management, while Semaphore showed how Ansible tasks can be made easier to run and track. From a cybersecurity point of view, both are useful: monitoring can help identify outages and unexpected changes, while controlled automation can reduce mistakes from repeated manual work. I would also need to secure the dashboards and credentials before using either tool in a real network.

