# 1. Set up the nodes
> A basic K8s cluster consists of three nodes; one control plane node and two worker nodes. You can have more than one control plane node for high availability. I will use three AWS EC2s. 

* I will use a specific version of Ubuntu
* micros are too weak. We need smalls or mediums
* Ubuntu
* t2.medium
* gp2 EBS volumes with 20GiB of storage
* flannel installed
* flux installed
* AMI ID: ami-070a44312706af845
* AMI Name: Ubuntu 18.04 -kubernetes-v1.12.2_flannel-2022-08-22-080845
* AMI Location: 892710030684/Ubuntu 18.04 -kubernetes-v1.12.2_flannel-2022-08-22-080845
* security group has complicated inbound rules

# 2. Install docker
> K8s requires a container runtime to run each node. Therefore, the next thing to do after standing up the servers is to install a runtime like docker or containerd onto each node.
> It may be a good idea to install an older docker package instead of the latest. This is because the latest is not always the most stable and kubeadm may not accept it.

**Add the GPG key**

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`


**Add the docker repo**

    sudo add-apt-repository \
    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
    $(lsb_release -cs) \
    stable"


**Anytime you add a repo, you have to update**

`sudo apt-get update`

`sudo apt-get install -y docker-ce=18.06.1~ce~3-0~ubuntu`


**To prevent the image from updating to new version, hold it using this command**

`sudo apt-mark hold docker-ce`


**Verify that docker is working**

`sudo docker version`


_Repeat all of these commands for the other two nodes_


# 3. Install Kubernetes

> Now that Docker is installed, we are ready to install Kubernetes. 


**Install GPG for K8s repos just like you did for docker**

`curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -`


**Add the repo by outputting to a file Kubernetes.list**

    cat << EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
    deb https://apt.kubernetes.io/ kubernetes-xenial main
    EOF


**Update after adding repo as always**

`sudo apt-get update`


**Install actual K8s packages**

_Here we are specifying a specific version_

`sudo apt-get install -y kubelet=1.15.7-00 kubeadm=1.15.7-00 kubectl=1.15.7-00`


**Hold the specific version so it does not update**

`sudo apt-mark hold kubelet kubeadm kubectl`


**After installing these components, verify that kubeadm is working by getting the version info.**

`kubeadm version`


# 4. Bootstrap the cluster

> Now we are ready to get a real Kubernetes cluster up and running! We will bootstrap the cluster on the control plane node. Then, we will join each of the two worker nodes to the cluster, forming an actual multi-node Kubernetes cluster.

**On the control plane node, initialize the cluster (It may take a while to finish). Within the command, we need to specify the pod network CIDR for a later step**

`sudo kubeadm init --pod-network-cidr=10.244.0.0/16`


**Set up the local kubeconfig**

`mkdir -p $HOME/.kube`

`sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`

`sudo chown $(id -u):$(id -g) $HOME/.kube/config`


**Verify that the cluster is responsive and that kubectl is working**

`kubectl version`

_You should get Server Version as well as Client Version. Displaying the server version means that we were successful communicating with the server api_

    Client Version: version.Info{Major:"1", Minor:"15", GitVersion:"v1.15.7", GitCommit:"6c143d35bb11d74970e7bc0b6c45b6bfdffc0bd4", GitTreeState:"clean", BuildDate:"2019-12-11T12:42:56Z", GoVersion:"go1.12.12", Compiler:"gc", Platform:"linux/amd64"}

    Server Version: version.Info{Major:"1", Minor:"15", GitVersion:"v1.15.12", GitCommit:"e2a822d9f3c2fdb5c9bfbe64313cf9f657f0a725", GitTreeState:"clean", BuildDate:"2020-05-06T05:09:48Z", GoVersion:"go1.12.17", Compiler:"gc", Platform:"linux/amd64"}


The `kubeadm init` command should output a kubeadm join command containing a token and hash. Copy that command and run it with sudo on both worker nodes. It should look something like this:

`sudo kubeadm join $some_ip:6443 --token $some_token --discovery-token-ca-cert-hash $some_hash`

`sudo kubeadm join <IP_ADDRESS> --token <TOKEN> \`
    `--discovery-token-ca-cert-hash sha256:<HASH>`


_If you have trouble with line breaks, just paste the command into a text editor, remove the line breaks and paste it back into the terminal._


**From your Kube Master node, verify that all nodes have successfully joined the cluster**

`kubectl get nodes`


_You should see all three of your nodes listed. It should look something like this:_


    NAME                           STATUS     ROLES    AGE     VERSION
    f8bbdd78c31c.mylabserver.com   NotReady   master   4m22s   v1.15.7
    f8bbdd78c32c.mylabserver.com   NotReady   <none>   85s     v1.15.7
    f8bbdd78c33c.mylabserver.com   NotReady   <none>   79s     v1.15.7


_Note: The nodes are expected to have a STATUS of NotReady at this point_


# 5. Configure networking

> Networking must be configured using plugins so that the cluster is fully functional. K8s supports many different networking plugins but we will use Flannel in this example

_Flannel documentation: https://coreos.com/flannel/docs/latest/_


**Configure iptables on all three nodes to prepare for the networking plugin**

_Putting it in a file will permanently set this value even if the server is restarted_

`echo "net.bridge.bridge-nf-call-iptables=1" | sudo tee -a /etc/sysctl.conf`


**For the last command to take effect immediately, do this:**

`sudo sysctl -p`


**Install Flannel in the cluster by running this only on the Master node**

_Apply just puts a configuration into our cluster. We're pulling the yaml for flannel off the internet_

`kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel-old.yaml`


**Now that networking is done, verify that all the nodes now have a STATUS of "Ready"**

`kubectl get nodes`


_You should see all three of your servers listed, and all should have a STATUS of "Ready". It should look something like this:_


    NAME                           STATUS   ROLES    AGE   VERSION
    f8bbdd78c31c.mylabserver.com   Ready    master   15m   v1.15.7
    f8bbdd78c32c.mylabserver.com   Ready    <none>   12m   v1.15.7
    f8bbdd78c33c.mylabserver.com   Ready    <none>   12m   v1.15.7


_Note: It may take a few moments for all nodes to enter the "Ready" status, so if they are not all "Ready", wait a few moments and try again._

_It is also a good idea to verify that the Flannel pods are up and running. Run `kubectl get pods -n kube-system` to get a list of system pods_

_Expected output:_


    NAME                                                   READY   STATUS    RESTARTS   AGE
    coredns-5d4dd4b4db-4hx4f                               1/1     Running   0          15m
    coredns-5d4dd4b4db-jb6gz                               1/1     Running   0          15m
    etcd-f8bbdd78c31c.mylabserver.com                      1/1     Running   0          14m
    kube-apiserver-f8bbdd78c31c.mylabserver.com            1/1     Running   0          15m
    kube-controller-manager-f8bbdd78c31c.mylabserver.com   1/1     Running   0          15m
    kube-flannel-ds-amd64-mh2c7                            1/1     Running   0          71s
    kube-flannel-ds-amd64-qk7zl                            1/1     Running   0          71s
    kube-flannel-ds-amd64-srnb6                            1/1     Running   0          71s
    kube-proxy-2g26k                                       1/1     Running   0          13m
    kube-proxy-cqls4                                       1/1     Running   0          15m
    kube-proxy-x7qwl                                       1/1     Running   0          12m
    kube-scheduler-f8bbdd78c31c.mylabserver.com            1/1     Running   0          14m


_You should have three pods with "flannel" in the name, and all three should have a status of "Running"._


# 6. Understand use of pods

> In order to run and manage containers with Kubernetes, you will need to use pods. We will create a simple pod and then we will look at some ways to explore and interact with pods in your Kubernetes cluster. When running pods on K8s, it is called 'scheduling'.


**Create a simple pod running an nginx container**


    cat << EOF | kubectl create -f -
    apiVersion: v1
    kind: Pod
    metadata:
      name: nginx
    spec:
      containers:
      - name: nginx
      image: nginx
    EOF


**Get a list of pods and verify that your new nginx pod is in the Running state**

`kubectl get pods`


**Get more information about your nginx pod**

`kubectl describe pod nginx`


**Delete the pod**

`kubectl delete pod nginx`


**Get more information about a specific node**

`kubectl describe node $node_name`


**Create a busy box pod to use for testing connectivity**

    cat << EOF | kubectl create -f -
    apiVersion: v1
    kind: Pod
    metadata:
      name: busybox
    spec:
      containers:
      - name: busybox
        image: radial/busyboxplus:curl
        args:
        - sleep
        - "1000"
    EOF


**Get the IP addresses of your pods**

`kubectl get pods -o wide`


**Get the IP address of one of the nginx pods, then contact that nginx pod from the busybox pod using the nginx pod's IP address**

`kubectl exec busybox -- curl $nginx_pod_ip`


# 7. Understand Deployments

> Deployments are an important tool if you want to take full advantage of the automation capabilities provided by Kubernetes. They are useful for scaling, rolling updates, and self-healing. We will also create a simple deployment in our cluster and explore how we can interact with it.

**Create a deployment**

    cat <<EOF | kubectl create -f -apiVersion: apps/v1
    kind: Deployment
    metadata: 
    name: nginx-deployment  
    labels: 
    app: nginx 
    spec: 
    replicas: 2  
    selector: 
    matchLabels: 
    app: nginx  
    template: 
    metadata: 
    labels: 
    app: nginx  
    spec:
    containers: 
    - name: nginx
    image: nginx:1.15.4 
    ports:
    - containerPort: 80
    EOF


**Get a list of deployments**

`kubectl get deployments`


**Get more information about a deployment**

`kubectl describe deployment nginx-deployment`


**Get a list of pods**

`kubectl get pods`

_You should see two pods created by the deployment._


# 8. Understand Services

> While deployments provide a great way to automate the management of your pods, you need a way to easily communicate with the dynamic set of replicas managed by a deployment. Services allow you to communicate with pods even if they are created or destroyed. It provides a load balancer for the pods... almost like an abstraction layer over the pods. 

**Create a NodePort service on top of your nginx pods**

    cat << EOF | kubectl create -f -
    kind: Service
    apiVersion: v1
    metadata:
      name: nginx-service
    spec:
      selector:
        app: nginx
      ports:
      - protocol: TCP
        port: 80
        targetPort: 80
        nodePort: 30080
      type: NodePort
    EOF


**Get a list of services in the cluster**
`kubectl get svc`

_You should see your service called nginx-service._
_Since this is a NodePort service, you should be able to access it using port 30080 on any of your cluster's servers. You can test this with the command `curl localhost:30080` and you should get an HTML response from nginx!_


## Kubernetes Components
* There are many important components that make up Kubernetes.
* kubeadm is a tool that automates much of the cluster setup. It allows us to build it more efficiently and establishes the control plane service on the control plane node as a container
* kubelet is an essential component to the cluster because it is an agent on each node that serves as a middle man between K8s API and docker containers. Manages each node by telling containers to spin up spin down
* kubectl is a tool that lets us administer the cluster
* NOTE: There are some issues being reported when installing version 1.12.2-00 from the Kubernetes ubuntu repositories. Please use version 1.15.7-00 for kubelet, kubeadm, and kubectl.
* etcd: Provides distributed, synchronized data storage for the cluster state
* kube-apiserver: Serves the K8s API, the primary interface for the cluster
* kube-controller-manager: Bundles several components into one package -- don't worry about this one
* kube-scheduler: Schedules pods to run on individual nodes
* kube-proxy: Handles network communication between nodes by adding firewall routing rules
* With kubeadm, many of these components are run as pods within the cluster itself


## Useful Commands
* kubectl get nodes
* kubectl get pods --all-namespaces
* kubectl get pods -o wide
* kubectl get pods -n cube-system
* sudo systemctl status kubelet