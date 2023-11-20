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

> `sudo mkdir -p /mc/vaulthunters`

I also want run my instances with a dedicated user account. (-b / sets the home folder to /mc, -s sets the user shell to bash)

> `sudo useradd -b / -s /bin/bash mc`

> `sudo pw mc` - This sets the password for the mc user.

Add group write permisions to my folder (the -R sets the permission recursively through the sub-folders)

> `sudo chmod -R g+w /mc

Add my user to the mc group:

> `sudo usermode -G mc -a myusername`

Install Java 17

> `apt install openjdk-17-jre`

Your linux system should be ready to go

## Preparing the base Forge install

In my opinion, this is the janky part of the install. To run Vault Hunters you need a Forge installation base for Minecraft that supports all of the mods that are required by Vault Hunters. There isn't an official Curse Forge installer for Linux, and the unofficial one requires a GUI. The easiest thing to do is probably just run your Vault Hunters server from a Ubuntu Desktop system. I don't want to do that, so I am going to improvise.

### Install Java

> `apt install openjdk-17-jre`

### Installing the Forge base system

Using my installation of Linux Mint (you can use Ubuntu Desktop or whatever) download Minecraft Forge - MC 1.18.2 from minecraftforge.net.

[Minecraft Forge - MC 1.18.2 Installer](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.18.2.html)

Double click the .jar file

![image](https://github.com/travisriddle/docs/assets/2999186/41f9b803-4680-47ee-a4a3-80fac86f8482)

Select Install server

![image](https://github.com/travisriddle/docs/assets/2999186/6ca86af2-fa34-43c1-beac-b03406e3035a)

![image](https://github.com/travisriddle/docs/assets/2999186/1f7a45ff-3931-4537-8dd8-f711c6b1dc22)

This will be the foundation of your Vault Hunters 3 server. Copy this files from your Linux desktop to the dedicated server

> `scp -r /home/travis/vaulthunters/* 192.168.0.40:/mc/vaulthunters`

We are all done with Linux Desktop 

### Prepare the Minecraft Server Instance

As the mc user:

> `cd /mc/vaulthunters`

> `rm run.bat` - We do not need this file on Linux

> `./run.sh`

> `vi eula.txt` - You can use _nano_ to edit the file instead of _vi_

Change eula=true:
![image](https://github.com/travisriddle/docs/assets/2999186/80559f6b-3ee5-4ccb-98f3-d0d49bf258ed)

> `vi user_jvm_args.txt` - You can use _nano_ to edit the file instead of _vi_

Remove the # and update memory value to at least 8G of memory

![image](https://github.com/travisriddle/docs/assets/2999186/e9db3f75-ac4e-48c5-853f-11517bac8d3e)

### Start the Minecraft instance for the first time

> `cd /mc/vaulthunters`

> `./run.sh --nogui`



