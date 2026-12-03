[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 10

## Topics covered
*What topics were covered in this session*
- **Ansible:** Undestanding provisioning Network automation using Ansible
- **GNS3:** Understanding the use of GNS3 (Graphical Network Simulator 3). A netwoek emulation platform used to create and test virtual network topologies.
- **Remote Desktop Protocol (RDP):** A method of remotely accessing the graphical desktop fo the Ubuntu Virtual Machine.
- **Cisco ISO and Dynamips:** Technologies used to emulate Cisco router for network configuration and testing.

## Personal Notes and research following this session
*Which class sessions and personal research refers to technology in this proposal. Link to examples.*
### Network automation with Ansible
Ansible is an automation tools that allows network administrators to manage and configure devices without manually logging into each devcie indiidually.

For Cisco IOS devices, Ansible can use the 'Network_cli' connection method to communicate with the device through its command-lin Interface (CLI)

This is usefull in larger organisations with multiple network hardware/infrastructure, as it reduces repetitive manual configuration work and helps maintain consistency between devices.

### GNS3 network emulation
GNS3 allows users to build virtual network envrionments containing routers, switches and other network devices, Unlike basic network simulation, GNS3 can emulate supported network operating systems using technologies like Dynamips.

For this session, GNS3 is installed inside an Ubuntu 24.04 virtual machine. This provides an environment where network devices cna be created and tested without physical networking hardware.

The cisco router images is imported separately becuase GNS3 does not provide licensed Cisco images.

Research: [GNS3 Documentation](https://docs.gns3.com/)

### Vagrant and Infrastructure as Code

Vagrant allows a virtual machine to be defined and deployed through configuration files.

The command `vagrant up` creates and starts the virtual machine using the Vagrantfile and its provisioning scripts.

This is an example of **Infrastructure as Code (IaC)** because the environment can be recreated from defined configurations rather than manually installing and configuring each component.

This is relevant to the COM511 Network Systems Automation module because IaC supports repeatable deployments, consistency and easier management of infrastructure.

### Idempotency
I learnt about **idempotency**.
Idempotency means taht running the same automation task multiple times should produce the same desired configuration without making unncessary changes. 
For example, if an Ansible playbook configures a router hostname, running it again should not modify the router if the hostname is already correct.
Ansible reports the outcomes of tasks using statuses such as `ok`, `changed` and `failed`.

This is particularly important in network automation because unnecessary configuration changes can introduce errors or interrupt network services.

Research: [Ansible Cisco IOS Configuration](https://docs.ansible.com/ansible/latest/collections/cisco/ios/ios_config_module.html)

## Exercises and results
*What exercises did you complete. What results. Screen shots and notes*
### Exercise 1: Creating the GNS3 virtual machine

Navigate to the GNS3 VM folder and deploy the virtual machine using Vagrant.

```powershell
cd sessions\session10\gns3-vm
vagrant up
```

Vagrant uses the configuration files to create an Ubuntu 24.04 virtual machine in VirtualBox and run the provisioning script.

The environment is designed to install GNS3, Ansible, a graphical desktop and other supporting software.

**Expected result:** The Ubuntu virtual machine starts and provisioning completes.

**Screenshot:** `Vagrant up and running`
![Vagrant Up](../images/session10/Vagrant_GNS3_upp.png)
![Vagrant status](../images/session10/Vagrant_GNS3_up2.png)

### Exercises 2: Connecting through remote Desktop 

Once the VM is loaded, brief stated that "The mouse and keyboard are not working", thus we will be using the Remote Desktop Connection to connect to the machine via our laptop and entering the ip address of `192.168.56.10`.

**Screenshot:** `Remote Desktop Connection`
![RDC](../images/session10/Remote_connection.png)

### Exercise 3: Load up GNS3

Due to the issue of running GNS on Ubuntu 24.04, we need to first stop and disable gns3 in terminal by:

```powershell
sudo systemctl stop gns3
sudo systemctl disable gns3
```
then load it back up by:

```powershell
gns3
```
**Screenshot:** `Loading up GNS3`
![GNS3](../images/session10/gns3_open.png)

### Exercise 4: Importing Cisco router images

Download the provided Cisco IOS from SOL page then place it within the `router-images` folder found within `C:\devel2\COM511_Network_Systems_Automation\sessions\session10\gns3-vm`

Then within the VM, unzip the images file by open a new terminal and enter:
```powershell
unzip -p c7200-adventerprisek9-mz.153-3.XB12.bin > c7200-adventerprisek9-mz.153-3.XB12.image
```
**Screenshot:** `unzip image`
![unzip](../images/session10/unzip.png)
**Screenshot:** `Router import`
![unzip](../images/session10/Router_Import.png)
**Result:** The evidence documents the image preparation and import stage.

This helped me understand that GNS3 uses additional emulation software, such as Dynamips, to run supported Cisco IOS images.

### Exercise 5: Creating the network topology

After importing the router, the next stage involved creating the network environment.

The purpose of the topology was to provide a virtual Cisco router that could communicate with the automation workstation.

This is necessary because Ansible must be able to reach the router over a network connection before executing configuration tasks.

![GNS3 network setup](../images/session10/network_setup.png)

**Result:** The screenshot documents the network topology used for the practical exercises.

### Exercise 6: Configuring the Cisco router

The next exercise focused on configuring the Cisco router to support network communication and remote administration.

For Ansible to manage a Cisco IOS router over SSH, the router requires a reachable IP address and suitable authentication settings.

The router configuration was carried out using the Cisco IOS command-line interface.

![Cisco router configuration](../images/session10/Router_Config.png)

**Result:** This stage involved preparing the router for network connectivity and later automation tasks.

It also demonstrated why initial device configuration is sometimes necessary before an automation tool can take over management.

### Exercise 7: Testing network connectivity and SSH
Before using Ansible, it is important to test whether the router can be reached across the network.
The `ping` command was used to test IP connectivity.
Ping uses Internet Control Message Protocol (ICMP) echo requests and replies to check whether a destination is reachable.

![Network ping test](../images/session10/Test_ping.png)

The next stage involved testing remote access to the Cisco router through SSH.

SSH provides an encrypted connection for remotely managing network devices.

![Router ping and SSH testing](../images/session10/Router_ping&ssh.png)

**Result:** The screenshots document the network connectivity and SSH testing stage.

This was an important part of troubleshooting because Ansible requires a working management connection before it can communicate with the router.

## Summary of learning
*What did you learn through these exercises*
