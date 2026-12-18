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
*What exercises did you complete. What results. Screen shots and notes*



## Summary of learning
*What did you learn through these exercises*
