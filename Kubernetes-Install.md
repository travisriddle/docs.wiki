Summary
Install a Kubernetes Cluster on my local infrastructure for testing and learning.

# Requirements
Ubuntu 22.04

# Reference

# Steps
## Install and configure containerd as a k8s container runtime
* `sudo apt install containerd`
* `sudo mkdir /etc/containerd`
* `containerd config default | sudo tee /etc/containerd/config.toml`
* Change the parameter SystemdCgroup = true
    + `sudo sed -i 's/            SystemdCgroup = false/            SystemdCgroup = true/' /etc/containerd/config.toml`
* Or you can manually change the parameter by editing the file
    + `sudo vi /etc/containerd/config.toml`

## Turn off swap
* `sudo swapoff -a`
* Modify fstab and comment out swap to prevent it from mounting on reboot
* Example:
![image](https://github.com/user-attachments/assets/c3500b2f-6318-4ab7-81b7-d485c503da9a)

## Modify /etc/sysctl.conf to enable packet forwarding for IPV4
`sudo sed -i 's/#net.ipv4.ip_forward=1/net.ipv4.ip_forward=1/' /etc/sysctl.conf`

## Create k8s.conf file to load modules
* /etc/modules-load.d/k8s.conf to load the following two modules<br>
`cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf`<br>
`overlay`<br>
`br_netfilter`<br>
`EOF`
*  Configure required modules<br>
`sudo modprobe overlay`<br>
`sudo modprobe br_netfilter`<br>
* Configure sysctl to persist after reboot<br>
`cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf`<br>
`net.bridge.bridge-nf-call-iptables  = 1`<br>
`net.bridge.bridge-nf-call-ip6tables = 1`<br>
`net.ipv4.ip_forward                 = 1`<br>
`EOF`
