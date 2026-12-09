[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 4

## Topics covered
*What topics were covered in this session*
- Automated bare metal deployment
- PXE (Preboot Execution Envrionment)
- Network booting
- NFS (Network File System)
- Automated operating system installation
- Relationship between DHCP, PXE, TFTP and NFS
- Testing NFS shares from a linux client
- Using the Vagrant-pxe example environment


## Personal Notes and research following this session
*Which class sessions and personal research refers to technology in this proposal. Link to examples.*
### PXE boot
PXE (Preboot Execution Environment) allows a computer to boot from a network rather than a local hard drive, USB stick or DVD. this is useful in enterprise environment where many computers need to be deployed automatically.
The PXE boot process follows these steps:
1. Client machine powers on.
2. Client contacts a DHCP server.
3. DHCP assigns an IP address.
4. PCE server provides the location of boot files.
5. Client downloads boot files using TFTP.
6. operating system installation files are retrieved from an NFS or HTTP server.
7. Operating system installtion begins automatically.

### NFS
NFS (Network Files System) allows directories on one Linux machine to be shared across a network and mounted on another linux system.
#### Benefits of NFS:
- Centralised storage
- Easy sharing of installation media
- Supports automated deployment environments
- Reduce duplication of files
### Relation to previous session
This session builds upon Session 3 DHCP concepts.
#### Without DHCP:
- PXE clients cannot obtain an IP address.
- PXE booting will fail.
- Automated deployment cannot begin.


## Exercises and results
*What exercises did you complete. What results. Screen shots and notes*
### Exercise 4.1: PXE server and client environment

The lab instructions start the PXE server first, then the client VM.

```bash
# From the vagrant-pxe example folder
cd server
vagrant up

# In another terminal, from the vagrant-pxe example folder
cd client
vagrant up
```

The client is expected to show a boot menu with Ubuntu installation options over HTTP or NFS, plus a local boot option. The intended test is to install Ubuntu, restart the client, and use **Local Boot** to check that Ubuntu has replaced Rocky Linux.

I have not attached screenshots for Session 4 in my personal evidence folder, so I am keeping this as a description of the lab rather than claiming that I completed and verified the installation.

### Exercise 4.2: Looking at the NFS share

The session notes also include an NFS test from the PXE server. The share provides installation files to the client over the network.

```bash
mkdir -p /mnt/nfs/shared1
mount 192.168.0.254:/srv/nfs/pxe/ubuntu/iso /mnt/nfs/shared1
ls /mnt/nfs/shared1
umount /mnt/nfs/shared1
```

The final challenge was to use Ansible to install Apache on the newly installed Ubuntu machine. This connects the installation stage to the configuration work from earlier sessions.

## Summary of learning

I learned that DHCP can be part of a larger deployment process, not just network addressing. PXE allows a computer to install its operating system from a network server, and Ansible can then take over the software configuration afterwards. I also understood why a deployment script can finish with an SSH error even though the operating system itself has installed. I would need a screenshot of the final Ubuntu boot to show this as a completed practical exercise.
