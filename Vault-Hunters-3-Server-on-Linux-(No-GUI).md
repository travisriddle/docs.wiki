# Description
This describes the steps I used to create a Vault Hunters 3 server running on a Ubuntu Linux server. While a Linux Desktop (GUI) is required to for part of the Curse Forge setup, it isn't required to run the server. On my system, the Ubuntu Linux server is virtualized using Proxmox. 

## Resources
* Proxmox 8.0.4
* Ubuntu Server 22.4.3 LTS 
* * 2 cores, 12GB memory 
* * IP Address 192.168.0.40 in this example.
* OpenJDK 17
* unzip
* Minecraft 1.18.2
* Vault Hunters 3rd Edition 3.12.4

## Prepare Linux environment

I decided to run all of my minecraft instances from the folder /mc. You can run it from the home directory of a dedicated user if you like, or /opt/myfavoriteminecraftvaulthuntersinstallationlocation to keep root clean. You do you. I am going with /mc because I would like to add a couple of users to a group that has write permissions on my installation folder, and I don't care if / has one more folder as this is a system dedicated to minecraft. In addition, I don't want to type /usr/local/mc or even /opt/mc.

> `sudo mkdir -p /mc/vaulthunters`

> `sudo mkdir /mc/server` - This is where I keep the Vault Hunters server files

> `sudo mkdir /mc/mods` - This is where I keep the mod packs I copy over from my PC

I also want to run my instances with a dedicated user account. 


> `sudo useradd -b / -s /bin/bash mc` - (-b / sets the home folder to /mc, -s sets the user shell to bash, mc is the user)

> `sudo pw mc` - This sets the password for the mc user.

Add group write permisions to my folder 

> `sudo chmod -R g+w /mc` - (the -R sets the permission recursively through the sub-folders)

Add my user to the mc group:

> `sudo usermode -G mc -a myusername` - (The -G mc adds the user to the group mc, the -a appends the user to the requested group)

Install Java 17

> `sudo apt install openjdk-17-jre -y`

You will also want to install unzip for later use

> `sudo apt install unzip -y`

Your linux system should be ready to go

## Preparing the base Forge install

In my opinion, this is the janky part of the install. To run Vault Hunters you need a Forge installation base for Minecraft that supports all of the mods that are required by Vault Hunters. There isn't an official Curse Forge installer for Linux, and the unofficial one requires a GUI. The easiest thing to do is probably just run your Vault Hunters server from a Ubuntu Desktop system. I don't want to do that, so I am going to improvise.

### Install Java

> `sudo apt install openjdk-17-jre`

### Installing the Forge base system

Using my installation of Linux Mint (you can use Ubuntu Desktop or whatever) download Minecraft Forge - MC 1.18.2 from minecraftforge.net.

[Minecraft Forge - MC 1.18.2 Installer](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.18.2.html)

Double click the .jar file

![image](https://github.com/travisriddle/docs/assets/2999186/41f9b803-4680-47ee-a4a3-80fac86f8482)

Select Install server

![image](https://github.com/travisriddle/docs/assets/2999186/6ca86af2-fa34-43c1-beac-b03406e3035a)

![image](https://github.com/travisriddle/docs/assets/2999186/1f7a45ff-3931-4537-8dd8-f711c6b1dc22)

This will be the foundation of your Vault Hunters 3 server. Copy these files from your Linux desktop to the dedicated server

> `scp -r /home/travis/vaulthunters/* 192.168.0.40:/mc/vaulthunters`

We are all done with Linux Desktop 

### Prepare the Minecraft Server Instance

As the mc user:

> `cd /mc/vaulthunters`

> `rm run.bat` - We do not need this file on Linux

> `./run.sh`

Change eula=true:

> `vi eula.txt` - You can use _nano_ to edit the file instead of _vi_

![image](https://github.com/travisriddle/docs/assets/2999186/80559f6b-3ee5-4ccb-98f3-d0d49bf258ed)

> `vi user_jvm_args.txt` - You can use _nano_ to edit the file instead of _vi_

Remove the # and update memory value to at least 8G of memory

![image](https://github.com/travisriddle/docs/assets/2999186/e9db3f75-ac4e-48c5-853f-11517bac8d3e)

### Start the Minecraft instance for the first time

> `cd /mc/vaulthunters`

> `./run.sh --nogui`

Once the server is up and running you should see the following:

![image](https://github.com/travisriddle/docs/assets/2999186/7644249a-9812-41cc-967f-b7c69fa71b21)

Stop the server:

> `stop`

![image](https://github.com/travisriddle/docs/assets/2999186/bfbd0217-3727-4eac-a1ee-509a1f825606)

### Download and extract the Vault Hunters server files
Because CurseForge is the way they are, they want to show you a bunch of ads and garbage links for stuff you don't want. This also makes it difficult to get an actual link to download the file directly, so I just download the file and copy it to my server.

[Vault Hunters 3 Curse Forge Files](https://www.curseforge.com/minecraft/modpacks/vault-hunters-1-18-2/files)

![image](https://github.com/travisriddle/docs/assets/2999186/a03ac655-18a2-429b-854f-b9a8a26f2086)

Select the newest upload and under the Additional Files select the Server File

![image](https://github.com/travisriddle/docs/assets/2999186/791aae64-5d79-4082-a1ad-cdf75a6e842e)

Select Download

![image](https://github.com/travisriddle/docs/assets/2999186/66c98fe0-4d45-4f26-b0da-969a8658b777)

This should start a download which saves to your default download location.

Open Terminal and copy the file to your server (I am using a Windows 11 PC)

> `scp C:\Users\travi\Downloads\Vault-Hunters-3rd-Edition-3.12.4-server-files.zip 192.168.0.40:/mc/server`

We will extract this file a little later on.

### Install CurseForge and Vault Hunters on the PC you will be playing from

[CurseForge Installer](https://www.curseforge.com/download/app)

I use the standalone app

Search for Vault Hunters 3 and select Install
![image](https://github.com/travisriddle/docs/assets/2999186/6fe54822-1e01-4e48-8124-8dec71e003af)

Once installation is complete, you will copy some of the folders over to your dedicated server. You can find where your files are located by right clicking Vault Hunters and selecting Open Folder

![image](https://github.com/travisriddle/docs/assets/2999186/a76845e1-a808-4df7-b008-3a56a40eb78d)

Using terminal run this command to copy these five folders (config, defaultconfigs, mods, patchouli_books, scripts)

> `scp ~/curseforge/config mc@192.168.0.40:/mc/mods/`

> `scp ~/curseforge/defaultconfigs mc@192.168.0.40:/mc/mods/`

> `scp ~/curseforge/mods mc@192.168.0.40:/mc/mods/`

> `scp ~/curseforge/patchouli_books mc@192.168.0.40:/mc/mods/`

> `scp ~/curseforge/scripts mc@192.168.0.40:/mc/mods/`

### Update your Minecraft instance with the Vault Hunters server files and folders

ssh to your Linux server

Extract the Vault Hunters server files that you uploaded earlier

> `cd /mc/vaulthunters`

> `unzip /mc/server/Vault*.zip`

If asked to replace files, select **A**

![image](https://github.com/travisriddle/docs/assets/2999186/d6a37be9-c479-4cc1-989b-01052a79ea48)

Copy the folders you uploaded from your PC. 

It is **important** to remove 2 mods that are client side only. If you do not remove these files, the server will not start.

> `rm /mc/mods/mods/torohealth-1.18-forge-2.jar`
> `rm /mc/mods/mods/LegendaryTooltips-1.18.2-1.3.1.jar`

The last step is to copy the folders from the mods directory (these are the folders you copied from your PC)

> `cp -r /mc/mods/* /mc/vaulthunters`

### Start your Vault Hunters 3 instance

I like to use the screen command to start the instance. This way I can disconnect without shutting down the server.

> `cd /mc/vaulthunters`

> `screen` - Press Enter

> `./run.sh --nogui`

Once the server is up and running, you can disconnect from screen

> `ctrl-a` then `d`

To reconnect

> `screen -list`

> `screen -r ####`

To stop the server

> `stop`




