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

# Now we are ready to get a real Kubernetes cluster up and running! We will bootstrap the cluster on the Kube master node. Then, we will join each of the two worker nodes to the cluster, forming an actual multi-node Kubernetes cluster.

# On the Kube master node, initialize the cluster (may take a while to finish):
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

# Set up the local kubeconfig:
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Verify that the cluster is responsive and that Kubectl is working:
kubectl version

# You should get Server Version as well as Client Version. The kubeadm init command should output a kubeadm join command containing a token and hash. Copy that command and run it with sudo on both worker nodes. It should look something like this:

Client Version: version.Info{Major:"1", Minor:"15", GitVersion:"v1.15.7", GitCommit:"6c143d35bb11d74970e7bc0b6c45b6bfdffc0bd4", GitTreeState:"clean", BuildDate:"2019-12-11T12:42:56Z", GoVersion:"go1.12.12", Compiler:"gc", Platform:"linux/amd64"}
Server Version: version.Info{Major:"1", Minor:"15", GitVersion:"v1.15.12", GitCommit:"e2a822d9f3c2fdb5c9bfbe64313cf9f657f0a725", GitTreeState:"clean", BuildDate:"2020-05-06T05:09:48Z", GoVersion:"go1.12.17", Compiler:"gc", Platform:"linux/amd64"}

# The kubeadm init command should output a kubeadm join command containing a token and hash. Copy that command and run it with sudo on both worker nodes. It should look something like this:

sudo kubeadm join $some_ip:6443 --token $some_token --discovery-token-ca-cert-hash $some_hash

sudo kubeadm join <IP_ADDRESS> --token <TOKEN> \
    --discovery-token-ca-cert-hash sha256:<HASH>


# From your Kube Master node, verify that all nodes have successfully joined the cluster:
kubectl get nodes

# You should see all three of your nodes listed. It should look something like this:
NAME                           STATUS     ROLES    AGE     VERSION
f8bbdd78c31c.mylabserver.com   NotReady   master   4m22s   v1.15.7
f8bbdd78c32c.mylabserver.com   NotReady   <none>   85s     v1.15.7
f8bbdd78c33c.mylabserver.com   NotReady   <none>   79s     v1.15.7

# Note: The nodes are expected to have a STATUS of NotReady at this point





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
