[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 3

## Topics covered

- Using Ansible to configure DHCP and DNS services.
- Setting up three Ubuntu VMs with Vagrant and an isolated VirtualBox network.
- Using `dnsmasq` for DHCP leases, reservations and local DNS records.
- Testing DHCP and DNS rather than just checking that the server is running.
- Looking at BIND as another option for DNS.

## Personal Notes and research following this session

This session carried on from the Ansible and Vagrant work in Session 2. Rather than installing a web server, the example uses Ansible to configure network services. I found this useful because DHCP and DNS are services I could use in the ACME network proposal.

The lab has an `ansible_controller` and two Ubuntu clients on the internal `dhcp_network`. The controller's address is `192.168.100.254`. Because the network is isolated from the host's usual VirtualBox DHCP service, it is easier to see where the addresses are coming from.

The example uses `dnsmasq` and an Ansible inventory to link the clients' MAC addresses to reserved IPs. It also sets up names under `lab.example.com`. The thing I needed to understand was that installing DHCP is only part of the job: the clients also need to receive the correct settings, and DNS needs to resolve the local names.

I also looked at how `tcpdump`, `nslookup` and `dig` can be used to troubleshoot the services. A server showing as active does not necessarily mean the clients can use it.

Research and lab resources:
- [Session 3 course notes](../../../sessions/session3/docs/sessionNotes.md)
- [Example 3.1: Vagrant, dnsmasq and Ansible](../../../sessions/session3/vagrant-examples/example3-1/README.md)
- [DHCP specification: RFC 2131](https://www.rfc-editor.org/rfc/rfc2131)
- [DNS concepts: RFC 1034](https://www.rfc-editor.org/rfc/rfc1034)



## Personal Notes and research following this session
*Which class sessions and personal research refers to technology in this proposal. Link to examples.*



## Exercises and results
*What exercises did you complete. What results. Screen shots and notes*



## Summary of learning
*What did you learn through these exercises*
