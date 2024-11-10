Summary
Install a Kubernetes Cluster on my local infrastructure for testing and learning.

# Requirements
Ubuntu 22.04

# Reference

# Steps
## Install and configure containerd as a k8s container runtime
### Modify /etc/sysctl.conf to enable packet forwarding for IPV4
`sudo sed -i 's/#net.ipv4.ip_forward=1/net.ipv4.ip_forward=1/' /etc/sysctl.conf`

### Create k8s.conf file to load modules
* Create /etc/modules-load.d/k8s.conf to load the following two modules<br>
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
* You can apply these settings without rebooting<br>
`sudo sysctl --system`
### Install containerd
* Use apt to install<br>
`sudo apt install containerd`<br>
* Create direcotry<br>
`sudo mkdir /etc/containerd`

* Create initial config file<br>
`containerd config default | sudo tee /etc/containerd/config.toml`
* Update the parameter SystemdCgroup = true<br>
`sudo sed -i 's/            SystemdCgroup = false/            SystemdCgroup = true/' /etc/containerd/config.toml`
* Or you can manually change the parameter by editing the file<br>
`sudo vi /etc/containerd/config.toml`

### Turn off swap
* Immediately turn off swap<br>
`sudo swapoff -a`<br>
* Modify fstab and comment out swap to prevent it from mounting on reboot<br>
Example:<br>
![image](https://github.com/user-attachments/assets/c3500b2f-6318-4ab7-81b7-d485c503da9a)

### Restart conatinerd
* Now that containerd is configured, we need to restart it to apply the new configuration
`sudo systemctl restart containerd`

## Install Kubernetes Tools
`sudo apt-get install -y apt-transport-https ca-certificates curl gpg`<br>
`curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg`<br>
`echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.31/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list`<br>
`sudo apt update`<br>
`sudo apt install -y kubelet kubeadm kubectl`<br>
`sudo apt-mark hold kubelet kubeadm kubectl`<br>
`sudo systemctl enable --now kubelet`<br>
`sudo kubeadm init`

