Three AWS EC2s: one control plane node and two worker nodes

K8s requires a container run time to run each node (docker or containers)

* kubeadm will allow me to build the cluster more efficiently. It will establish the control pane service on the control plane node as a container
* kubelet is an agent
* kubectl is our cli

# Setting up the servers
Ubuntu
micros are too weak. We need smalls or mediums

# The first step in setting up a new cluster is to install a container runtime such as Docker. In this lesson, we will be installing Docker on our three servers in preparation for standing up a Kubernetes cluster.

# Add the GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# Add the docker repo
sudo add-apt-repository \
"deb [arch=amd64] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) \
stable"

# Anytime you add a repo, you have to update
sudo apt-get update

# Install docker
# Installing a specific package from the lesson but you might want to update to new version. However, kubeadm may not accept the new version if it is not stable. 
sudo apt-get install -y docker-ce=18.06.1~ce~3-0~ubuntu

# To prevent the image from updating to new version, hold it using this command
sudo apt-mark hold docker-ce

# You can verify that docker is working by running this command:
sudo docker version

# Repeat all of these commands for the other two nodes


## Now that Docker is installed, we are ready to install the Kubernetes components ## 
kubeadm is a tool that automates much of the cluster setup
kubelet is an essential component to the cluster because it is an agent on each node that serves as a middle man between K8s API and docker containers. Manages each node by telling containers to spin up spin down
kubectl is a tool that lets us administer the cluster


# NOTE: There are some issues being reported when installing version 1.12.2-00 from the Kubernetes ubuntu repositories. Please use version 1.15.7-00 for kubelet, kubeadm, and kubectl.

# Install GPG for K8s repos just like you did for docker
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

# Add the repo -- outputting file
cat << EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF

# update after adding repo as always
sudo apt-get update

# Install actual K8s packages -- specific packages
sudo apt-get install -y kubelet=1.15.7-00 kubeadm=1.15.7-00 kubectl=1.15.7-00

# Holding specific version
sudo apt-mark hold kubelet kubeadm kubectl

# After installing these components, verify that kubeadm is working by getting the version info.
kubeadm version

## Bootstrap the cluster ## 




kubectl get nodes
kubectl get pods --all-namespaces


Ubuntu
t2.medium
gp2 EBS volumes with 20GiB of storage
flannel installed
flux installed
AMI ID: ami-070a44312706af845
AMI Name: Ubuntu 18.04 -kubernetes-v1.12.2_flannel-2022-08-22-080845
AMI Location: 892710030684/Ubuntu 18.04 -kubernetes-v1.12.2_flannel-2022-08-22-080845

security group has complicated inbound rules
