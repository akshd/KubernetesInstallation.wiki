Welcome to the KubernetesInstallation wiki!

[Kubernetes installation steps:](https://www.edureka.co/blog/install-kubernetes-on-ubuntu)


Master and Slave setup:
1. Update your Repository 
sudo su
apt-get update

2. Disable or Turn Off Swap space
swapoff -a
nano /etc/fstab - comment line include swap

3. Update Hostname, Host and set static Ip
nano /etc/hostname

4. Install OpenSSH server and Docker
sudo apt-get install openssh-server
sudo su
apt-get update
apt-get install -y docker.io

5. Install kubeadm, Kubelet and kubectl 

Only on Master:

