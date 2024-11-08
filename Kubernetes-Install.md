Summary
Install a Kubernetes Cluster on my local infrastructure for testing and learning.

# Requirements
Ubuntu 22.04

# Reference

# Steps
## Install and configure containerd
* `sudo apt install containerd`
* `sudo mkdir /etc/containerd`
* `containerd config default | sudo tee /etc/containerd/config.toml`
* Change the parameter SystemdCgroup = true
    + `sudo sed -i 's/            SystemdCgroup = false/            SystemdCgroup = true/' /etc/containerd/config.toml`
* Or you can manually change the parameter by editing the file
    + `sudo vi /etc/containerd/config.toml`