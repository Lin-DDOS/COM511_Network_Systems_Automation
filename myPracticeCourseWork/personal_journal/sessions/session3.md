[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 3

## Topics covered

- Using Ansible to configure DHCP and DNS services.
- Setting up three Ubuntu VMs with Vagrant and an isolated VirtualBox network.
- Using `dnsmasq` for DHCP leases, reservations and local DNS records.
- Testing DHCP and DNS rather than just checking that the server is running.
- Looking at BIND as another option for DNS.

## Personal Notes and research following this session

This session carried on from the Ansible and Vagrant work in Session 2. Rather than installing a web server, the example uses Ansible to configure network services.

The lab has an `ansible_controller` and two Ubuntu clients on the internal `dhcp_network`. The controller's address is `192.168.100.254`. Because the network is isolated from the host's usual VirtualBox DHCP service, it is easier to see where the addresses are coming from.

The example uses `dnsmasq` and an Ansible inventory to link the clients' MAC addresses to reserved IPs. It also sets up names under `lab.example.com`. The thing I needed to understand was that installing DHCP is only part of the job: the clients also need to receive the correct settings, and DNS needs to resolve the local names.

I also looked at how `tcpdump`, `nslookup` and `dig` can be used to troubleshoot the services. A server showing as active does not necessarily mean the clients can use it.

Research and lab resources:
- [Session 3 course notes](../../../sessions/session3/docs/sessionNotes.md)
- [Example 3.1: Vagrant, dnsmasq and Ansible](../../../sessions/session3/vagrant-examples/example3-1/README.md)
- [DHCP specification: RFC 2131](https://www.rfc-editor.org/rfc/rfc2131)
- [DNS concepts: RFC 1034](https://www.rfc-editor.org/rfc/rfc1034)


## Exercises and results

### Exercise 3.1: Setting up the lab machines

I worked with the Vagrant example that defines an Ansible controller and two Ubuntu clients. The first part was to look at the Vagrant network settings, particularly the internal network and assigned MAC addresses.

```bash
cd sessions/session3/vagrant-examples/example3-1
vagrant up
vagrant status
```

![Session 3 example environment](../images/session3/example3-1.png)

`vagrant status` shows the controller, both Ubuntu guests and the additional `ubuntu_bind` VM running. My first SSH command failed because I used `ansible_controller` instead of the Vagrant machine name `ansible_controler`. After correcting the spelling, I got into the Ubuntu VM. The SSH connection to `192.168.100.254` then showed a broken-pipe error, so I would still need to check that connection.

### Exercise 3.2: DHCP and DNS configuration

The next part of the exercise was to work through the Ansible configuration for `dnsmasq` and see how the server settings are generated from the inventory.

```bash
# From the Ansible controller, in the example's shared folder
cd /vagrant/ansible/project-ansible3-1
ansible-playbook -i inventory/dev/hosts.ini setup-dnsmasq-server.yml
```

![Ansible dnsmasq playbook](../images/session3/Screenshot%202026-10-14%20120837.png)

The playbook finished with `ok=12`, `changed=8`, `unreachable=0` and `failed=0`. It generated DHCP reservations for `ubuntu-1` (`192.168.100.10`) and `ubuntu-2` (`192.168.100.20`) and local DNS entries for both machines.

![dnsmasq service status](../images/session3/Screenshot%202026-10-14%20120916.png)

I checked `sudo systemctl status dnsmasq` and it showed `active (running)`. There was also a `resolvconf` message about the missing `dbus-org.freedesktop.resolve1.service`, but the `dnsmasq` service still started. These screenshots confirm the playbook and service status, not a completed DNS lookup from a client.

The course example also uses `setup-guest-dns.yml` to set the guests' DNS server, followed by lookup tests. That showed me why setting up a service and configuring the clients to use it are two separate steps.

## Summary of learning

I learned how Ansible can be used for more than installing software. In this example it creates the DHCP/DNS configuration that the other machines depend on. The main thing I took from it was to check the result from the client side, not just assume everything works because the playbook ran. This also gives me a practical example to refer back to when working on DHCP and DNS for ACME.

