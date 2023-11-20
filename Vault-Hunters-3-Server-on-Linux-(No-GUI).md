# Description
This describes the steps I used to create a Vault Hunters 3 server running on a Linux (Ubuntu) server without a GUI. On my system, the Linux server is virtualized using Proxmox. 

## Resources
* Proxmox 8.0.4
* Ubuntu Server 22.4.3 LTS
* OpenJDK 17
* Minecraft 1.18.2
* Vault Hunters 3rd Edition 3.12.4

## Prepare Linux environment

I decided to run all of my minecraft instances from the folder /mc. You can run it from the home directory of a dedicated user if you like, or /opt/myfavoriteminecraftvaulthuntersinstallationlocation to keep root clean. You do you. I am going with /mc because I would like to add a couple of users to a group that has write permissions on my installation folder, and I don't care if / has one more folder for a dedicated system. In addition, I don't want to type /usr/local/mc or even /opt/mc.

> `sudo mkdir -p /mc/vh`

I also want run my instances with a dedicated user account. (-b / sets the home folder to /mc, -s sets the user shell to bash)

> `sudo useradd -b / -s /bin/bash mc`

Add group write permisions to my folder (the -R sets the permission recursively through the sub-folders)

> `sudo chmod -R g+w /mc

Add my user to the mc group:

> `sudo usermode -G mc -a myusername`

Install Java 17

> `apt install openjdk-17-jre`

Your linux system should be ready to go

## Preparing the base Forge install

In my opinion, this is the janky part of the install. To run Vault Hunters you need a Forge installation base for Minecraft that supports all of the mods that are required by Vault Hunters. There isn't an official Curse Forge installer for Linux, and the unofficial one requires a GUI. The easiest thing to do is probably just run your Vault Hunters server from a Ubuntu Desktop system. I don't want to do that, so I am going to improvise.

### Installing the Forge base system

Using an installation of Linux Mint (you can just fire up Ubuntu Desktop or Linux Mint or whatever) Download and install Minecraft Forge - MC 1.18.2

[Minecraft Forge - MC 1.18.2 Installer](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.18.2.html)

