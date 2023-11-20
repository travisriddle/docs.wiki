# Description
This describes the steps I used to create a Vault Hunters 3 server running on a Linux (Ubuntu) server without a GUI. On my system, the Linux server is virtualized using Proxmox. 

## Resources
* Proxmox 8.0.4
* Ubuntu Server 22.4.3 LTS
* OpenJDK 17
* Minecraft 1.18.2
* Vault Hunters 3rd Edition 3.12.4

## Prepare Linux
Ubuntu 22.4.3 has been installed

I decided to run all of my minecraft instances from /mc on the system. 

> `cd /`

> `mkdir mc`

I also want run my instances with a dedicated user account.

