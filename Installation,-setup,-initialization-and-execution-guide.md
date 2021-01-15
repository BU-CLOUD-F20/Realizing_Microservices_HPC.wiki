Welcome to the Realizing_Microservices_HPC wiki!

# Overview

In this GitHub wiki we will focus on describing the specific setup in which we achieved to get our project to run. For a description of our project and our roadmap please see our readme.

The following sections will be discussed here:
1. [Cloud Setup](https://github.com/BU-CLOUD-F20/Realizing_Microservices_HPC/wiki/Installation,-setup,-initialization-and-execution-guide#1-cloud-setup)
2. [Kubernetes Cluser Setup](https://github.com/BU-CLOUD-F20/Realizing_Microservices_HPC/wiki/Installation,-setup,-initialization-and-execution-guide#2-kubernetes-cluster-setup)
3. [Kubevirt Setup](https://github.com/BU-CLOUD-F20/Realizing_Microservices_HPC/wiki/Installation,-setup,-initialization-and-execution-guide#3-kubevirt-setup)
4. [Containerized Lustre Setup](https://github.com/BU-CLOUD-F20/Realizing_Microservices_HPC/wiki/Installation,-setup,-initialization-and-execution-guide#4-containerized-lustre-setup)
5. [Operator Setup](https://github.com/BU-CLOUD-F20/Realizing_Microservices_HPC/wiki/Installation,-setup,-initialization-and-execution-guide#5-operator-setup)
6. [Bare Metal Machines Setup](https://github.com/BU-CLOUD-F20/Realizing_Microservices_HPC/wiki/Installation,-setup,-initialization-and-execution-guide#6-cloudlab---bare-metal-machines-setup)
7. [Freeflow TCP Setup](https://github.com/BU-CLOUD-F20/Realizing_Microservices_HPC/wiki/Installation,-setup,-initialization-and-execution-guide#7-freeflow-tcp-setup)
8. [Freeflow RDMA Setup Attempts and Lessons Learned](https://github.com/BU-CLOUD-F20/Realizing_Microservices_HPC/wiki/Installation,-setup,-initialization-and-execution-guide#8-freeflow-rdma-setup-attempts-and-lessons-learned)
9. [Containerized SRIOV RDMA Setup Attempts and Lessons Learned](https://github.com/BU-CLOUD-F20/Realizing_Microservices_HPC/wiki/Installation,-setup,-initialization-and-execution-guide#9-containerized-sriov-rdma-setup-attempts-and-lessons-learned)

## 1. Cloud Setup  

Since we were kindly provided with free-of-charge cloud resources by [MOC](https://kaizen.massopen.cloud/dashboard/auth/login/?next=/dashboard/) we decided to use this in order to develop our project. We used two clusters in order to enable our team to work in parallel. Every cluster is comprised by three nodes; one master node and two workers. By studying the documentation of other repositories we tried to use throughout this semester we have understood that even the slightest differences in a setup can be proven critical for people who try to reproduce our work so we will try to mention every detail - even if that seems a bit tiring to the reader some times. In order to create our clusters we followed closely MOC/OpenStack's [tutorial](https://docs.massopen.cloud/en/latest/openstack/OpenStack-Tutorial-Index.html).

We will refer to our first cluster as prod1 and to our second cluster as prod2. In _prod1_ we have used `centos-8-x86_64` and in _prod2_ we have used `centos-7-x86_64`.

In _prod1_ the master node name we used is _master-node_ and the respective worker nodes names are _worker-node1_ and _worker-node2_. Their respective private IPs are `192.168.100.10`, `192.168.100.15`, `192.168.100.4`. The master node also exposes a public IP (`128.31.25.124`) which we use in order to ssh into it. Those IPs are created by MOC during the creation of the cluster and in order to reproduce our work you should replace their values with your own. In order to be able to ssh to the worker nodes you will have to use ssh forwarding. To do so you should execute `ssh -A -i ~/.ssh/lustre-ssh.key centos@128.31.25.124` in your local machine (you should adjust the ssh key path, the user name and the master-node IP to your own values) and then you should use `ssh centos@192.168.100.15` to enter _worker-node1_.

We have followed a very similar layout in _prod2_. The respective values that we used here are _master-node-prod2_, _worker-node1-prod2_, _worker-node2-prod2_ and their IPs are `192.168.100.15`, `192.168.100.17`, `192.168.100.19`. Finally the master public IP is `128.31.25.70`. One minor difference for prod2 is that instead of using one of the default instance flavors provided by MOC we created a new one. In order to do so we created a new volume for which we used as a base image the default `centos-7-x86_64`. Then we booted our instance from there. The reason behind this is that we noticed that there wasn’t any default flavors that provided storage over 25GB and in prod1 we encountered issues with that limit.

As a last note to this part, if there are multiple people working on your project, make sure that you add manually after the cluster's creation their ssh pubKeys to the `./ssh/authorized_keys` file of every node since MOC does not support that out of the box.

## 2. Kubernetes Cluster Setup  

For Kubernetes we used this version:  
`Client Version: version.Info{Major:"1", Minor:"19", GitVersion:"v1.19.3", GitCommit:"1e11e4a2108024935ecfcb2912226cedeafd99df", GitTreeState:"clean", BuildDate:"2020-10-14T12:50:19Z", GoVersion:"go1.15.2", Compiler:"gc", Platform:"linux/amd64"}`  

`Server Version: version.Info{Major:"1", Minor:"19", GitVersion:"v1.19.3", GitCommit:"1e11e4a2108024935ecfcb2912226cedeafd99df", GitTreeState:"clean", BuildDate:"2020-10-14T12:41:49Z", GoVersion:"go1.15.2", Compiler:"gc", Platform:"linux/amd64"}`

Our Kubernetes cluster is intended to have one container in every pod and one pod in every physical node. In order to setup our cluster in _prod1_ we used the following commands (as always ensure that you swap our values for yours):

We update the DNS  
`# cat <<EOF>> /etc/hosts
192.168.100.15 master-node
192.168.100.17 node-1 worker-node-1
192.168.100.19 node-2 worker-node-2
EOF`  

We permanently disable Selinux, as this is required to allow containers to access the host filesystem, which is needed by pod networks and other services  
`# setenforce 0`  
`# sed -i --follow-symlinks 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/sysconfig/selinux`  
`# reboot`  

Configure the firewall rules on the ports in a naive way to avoid any kind of networking issues  
`# firewall-cmd --permanent --add-port=1-60000/tcp`  
`# firewall-cmd --permanent --add-port=1-60000/udp`  
`# firewall-cmd --reload`  
`# modprobe br_netfilter`  
`# echo '1' > /proc/sys/net/bridge/bridge-nf-call-iptables`  

Install and enable Docker  
`# dnf config-manager --add-repo=https://download.docker.com/linux/centos/docker-ce.repo`  
`# dnf install https://download.docker.com/linux/centos/7/x86_64/stable/Packages/containerd.io-1.2.6-3.3.el7.x86_64.rpm`  
`# dnf install docker-ce`  
`# systemctl enable docker`  
`# systemctl start docker`  

Install Kubeadm/kubelet  
`# cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
EOF`  
`# dnf install kubeadm -y`  
`# systemctl enable kubelet`  
`# systemctl start kubelet`  

Initialize our cluster  
`# swapoff -a`  
`# kubeadm init`  

Note: Make sure you copy the (respective) following command and you store it, it will be useful in a bit  
`# kubeadm join 192.168.0.47:6443 --token nu06lu.xrsux0ss0ixtnms5 –discovery token-ca-cert-hash sha256:f996ea35r4353d342fdea2997a1cf8caeddafd6d4360d606dbc82314683478hjmf7`  

Enable the user:  

For root use:  
`# mkdir -p $HOME/.kube`  
`# cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`  
`# chown $(id -u):$(id -g) $HOME/.kube/config`  

For sudo enabled user use:  
`$ mkdir -p $HOME/.kube`  
`$ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`  
`$ sudo chown $(id -u):$(id -g) $HOME/.kube/config`  

Confirm the kubectl is working as expected:  
`# kubectl get nodes`  

The master-node should show up as not ready since we haven’t yet initialized an overlay network.  

Setup a simple Weavenet overlay network:  
`# export kubever=$(kubectl version | base64 | tr -d '\n')`  
`# kubectl apply -f "https://cloud.weave.works/k8s/net?k8s-version=$kubever`  

And verify that now the master-node is ready:  
`# kubectl get nodes`  

The master-node should show up now as ready.  

Then, we perform the same steps that we did for the master for each of the worker nodes up until the Install Kubeadm/kubelet step (inclusive)  

Finally, we execute the command we saved before ( `# kubeadm join 192.168.0.47:6443 --token nu06lu.xrsux0ss0ixtnms5  --discovery-token-ca-cert-hash sha256:f996ea35r4353d342fdea2997a1cf8caeddafd6d4360d606dbc82314683478hjmf78` ) in each of the workers.  

Now, by executing this:  
`# kubectl get nodes`  
You should be able to see the whole Kubernetes cluster Ready  

## 3. KubeVirt Setup  

Firstly we need to install KubeVirt:  
`$ kubectl create namespace kubevirt`  
`$ kubectl create configmap -n kubevirt kubevirt-config --from-literal debug.useEmulation=true`  
`export RELEASE=v0.35.0`  
`$ kubectl apply -f https://github.com/kubevirt/kubevirt/releases/download/${RELEASE}/kubevirt-operator.yaml`  
`$ kubectl apply -f https://github.com/kubevirt/kubevirt/releases/download/${RELEASE}/kubevirt-cr.yaml`  

Usually the setup process takes some time (2-4 minutes) before the KubeVirt pods are ready. You should be able to check their status executing this:  
`kubectl get pods -n kubevirt`

## 4. Containerized Lustre Setup    

Now that we have our cloud cluster, our Kubernetes cluster and KubeVirt installed we can proceed into setting up the containerized Lustre.  
Firstly, we need to create the mounting points that Lustre will use. If you look carefully in our [yaml files](https://github.com/BU-CLOUD-F20/Realizing_Microservices_HPC/tree/master/kubernetes_lustre_config/yaml) you will notice inside every Persistent Volume (pv) file that there exists a path to the mounting point. Right now our mounting point for the MGS for example is the `/pvc-data/mgt`. Before proceeding with the execution of those files we have to go in the node that each component will be deployed and create those mounting points. So for example, for the MGS, we have to go to _master-node-prod2_ as we can notice at the bottom of the yaml script. Then we would execute `mkdir /pvc-data/mgt`. Please make sure you follow this for every Lustre VM before moving forward. Moreoever, you will need to create an ssh keypair in order to later be able to ssh into the Lustre VMs you will create. The public key of this pair should be inserted in every startup script while the private key should be located on the master-node. Now we are actually ready to deploy our containerized Lustre. In order to automate the process we have created a script that executes all the necessary commands, it is the _create-lustre.sh_ that you may find under the kubernetes lustre config directory.  

In case you see errors while executing the creation shell scripts please try and execute the commands one by one. Timing can be important between the different steps. After executing the creation script you should verify that your containerized Lustre is up and running. To do so:

Obtain the IP address of the client VM:  
`kubectl get vmis`  
  
SSH into the Client VM:  
`ssh {IP}`  
  
Check Lustre components' connections status:  
`sudo lctl dl`  
  
Validate the mounted Lustre Filesystem:  
`df -h /lustrefs`  
  
Check Lustre Filesystem utilization status:  
`sudo lfs df -h`  
  
Write any content to the Lustre Filesystem (as root):  
`cd /lustrefs`  
`echo "Hi! From Client1" > demo.txt`  

## 5. Operator Setup
First install operator-sdk as follows:

`$ RELEASE_VERSION=v1.2.0`<br>
`$ curl -LO https://github.com/operator-framework/operator-sdk/releases/download/${RELEASE_VERSION}/operator-sdk-${RELEASE_VERSION}-x86_64-linux-gnu`<br>
`$ chmod +x operator-sdk-${RELEASE_VERSION}-x86_64-linux-gnu && sudo mkdir -p /usr/local/bin/ && sudo cp operator-sdk-${RELEASE_VERSION}-x86_64-linux-gnu /usr/local/bin/operator-sdk && rm operator-sdk-${RELEASE_VERSION}-x86_64-linux-gnu`<br>

A prerequisite is to also have the Lustre MGS, MDS and Client already running in your cloud setup. Under go/podset-operator/ project directory run the following yaml script commands to setup and run the operator in Kubernetes:

`# Setup Service Account`<br>
`$ kubectl create -f deploy/service_account.yaml`<br>
`# Setup RBAC`<br>
`$ kubectl create -f deploy/role.yaml`<br>
`$ kubectl create -f deploy/role_binding.yaml`<br>
`# Setup the CRD`<br>
`$ kubectl create -f deploy/crds/app.example.com_podsets_crd.yaml`<br>
`# Setup the CR`<br>
`$ kubectl create -f deploy/crds/app.example.com_podsets_cr.yaml`<br>

To deploy the operator you then run the following command:

`# Deploy the podset-operator`<br>
`$ kubectl create -f deploy/operator.yaml`

To run the operator locally similarly to running a "go run" you then run the following command at the root of the project folder:

`# run locally`<br>
`$ operator-sdk up local`

The user can scale up or down the number of OSS(object storage service) manually or by setting the OSS custom resource variable to -1 to allow the operator to automatically scale the Lustre filesystem. The following are example custom resource settings:

`$ echo "apiVersion: app.example.com/v1alpha1`<br>
`kind: PodSet`<br>
`metadata:`<br>
`  name: example-podset`<br>
`spec:`<br>
`  oss: 1" | kubectl apply -f -`<br>

`$ echo "apiVersion: app.example.com/v1alpha1`<br>
`kind: PodSet`<br>
`metadata:`<br>
`  name: example-podset`<br>
`spec:`<br>
`  low: 20" | kubectl apply -f -`<br>

`$ echo "apiVersion: app.example.com/v1alpha1`<br>
`kind: PodSet`<br>
`metadata:`<br>
`  name: example-podset`<br>
`spec:`<br>
`  high: 70" | kubectl apply -f -`<br>

`$ echo "apiVersion: app.example.com/v1alpha1`<br>
`kind: PodSet`<br>
`metadata:`<br>
`  name: example-podset`<br>
`spec:`<br>
`  period: 5" | kubectl apply -f -`<br>

## 6. CloudLab - Bare Metal Machines Setup

To support RDMA communication, select the nodes with NIC that suport RDMA. Eg. node xl170 with Two Dual-port Mellanox ConnectX-4 25 GB NIC
To check NIC:

`$ lspci | grep Ethernet`

### Setup RoCE RDMA environment:
```sh
sudo apt upgrade
sudo apt-get update
sudo apt install rdma-core
sudo apt-get install libibverbs-dev
sudo apt-get install libmlx4-1 libmlx5-1 ibutils rdmacm-utils libibverbs1 ibverbs-utils perftest infiniband-diags
sudo rxe_cfg
sudo rxe_cfg start
lsmod | grep rdma_rxe
sudo rxe_cfg status
ibv_devices
ibstat mlx5_0
sudo rxe_cfg add eno49
sudo rxe_cfg status
ibv_devinfo -d mlx5_0
```

### Setup Mellanox Infiniabnd RDMA environment:

Install Mellanox MFT:
https://community.mellanox.com/s/article/getting-started-with-mellanox-firmware-tools--mft--for-linux
```sh
mst start
mst status -v
ibstat
ibv_devices
```


### Test RDMA with pingpong test:
Server side:

`ibv_rc_pingpong -g 0 -d mlx5_0 -i 1`

Client side

`ibv_rc_pingpong -d mlx5_0 -g 0 <server IP>`



## 7. Freeflow TCP Setup

This section will show all the steps needed to install Freeflow-TCP mode over a cluster of two or more nodes.

Install Docker and Weave on each node:

```
# Docker
sudo yum install docker -y
sudo systemctl enable docker
sudo systemctl start docker

# Weave
sudo curl -L git.io/weave -o /usr/local/bin/weave
sudo chmod a+x /usr/local/bin/weave
```

Pick one of the nodes (let's call it node 0) on which we will launch weave:

```
weave launch
eval $(weave env)
docker run -itd --name dummy0 weaveworks/ubuntu
​
docker exec -it dummy0 /bin/bash

# Inside the container
apt-get update
apt-get install iputils-ping iperf3 iproute2 -y
ip -c a
```

Add all other nodes to the weave network (and repeat for every other node):

```
weave launch 128.110.155.72    # replace with the IP address of node 0
eval $(weave env)
docker run -itd --name dummy1 weaveworks/ubuntu
​
docker exec -it dummy1 /bin/bash

# Inside the container
apt-get update
apt-get install iputils-ping iperf3 iproute2 -y
ip -c a
```

The weave network is now set up. These dummy containers can now ping each other over weave. All newly added containers will be automatically attached to Weave network

Now we need to set up a Freeflow overlay router on each host/node. 

On every node:
```
# Replace HOST_IP_PREFIX with the node's own IP address
docker run -itd --privileged --net=host -v /freeflow:/freeflow -e "HOST_IP_PREFIX=128.110.155.72/22" --name freeflow freeflow/freeflow:tcp
```

Now let's set up a Freeflow client container on each host/node.

On every node:
```
docker run -itd -v /freeflow:/freeflow -e "VNET_PREFIX=10.32.0.0/12" -e "LD_PRELOAD=/freeflow/libfsocket.so" --name myclient ubuntu:16.04
​
docker exec -it myclient /bin/bash

# Inside the container
apt-get update
apt-get install iputils-ping iperf3 iproute2 -y
ip -c a
```

All set. Freeflow-TCP should be successfully installed. The client containers can now ping each other with Freeflow's enhanced performanece.

## 8. FreeFlow RDMA Setup attempts and lessons learned

For Freeflow RDMA mode, we are using "experiments" on CloudLab platform.

In general, Freeflow RDMA mode has requirements on OS version and Mellanox OFED (a.k.a mlnx-ofex) version. Here is a list of versions that we tested and confirmed that they are **NOT** working:

- Ubuntu 18.04
- Ubuntu 16.04 + mlnx-ofed 5.1-2.5.8.0
- Ubuntu 16.04 + mlnx-ofed 5.1-0.6.6.0
- Ubuntu 16.04 + mlnx-ofed 5.0-2.1.8.0
- Ubuntu 16.04 + mlnx-ofed 5.0-1.0.0.0
- Ubuntu 16.04 + mlnx-ofed 4.7-3.2.9.0
- Ubuntu 16.04 + mlnx-ofed 4.5-1.0.1.0
- Ubuntu 14.04 + mlnx-ofed 5.1-2.5.8.0
- Ubuntu 14.04 + mlnx-ofed 5.1-0.6.6.0
- Ubuntu 14.04 + mlnx-ofed 5.0-2.1.8.0
- Ubuntu 14.04 + mlnx-ofed 5.0-1.0.0.0



### Start CloudLab experiment

Use [this source code](https://github.com/BU-CLOUD-F20/Realizing_Microservices_HPC/blob/master/cloudlab/cloudlab-profile-source.py) to create a CloudLab profile first, and use that profile to create a new experiment with the following settings:

- **Number of Nodes: 2** (at least 2)
- **Select OS image: Ubuntu 14.04 (x64)** (same OS version as in [Freeflow doc](https://github.com/microsoft/Freeflow/blob/master/README.md))
- **Link Speed: 25Gb/s with Mellanox NIC** (recommend)
- **Cluster: CloudLab Utah** (recommend)

Let's assume now we have 2 nodes (these are also called "host" in the following part):

- node-0 `128.110.155.2`
- node-1 `128.110.155.14`



### Prerequisites

#### Docker

We need to install Docker on each node. Note: DON'T use `apt install docker.io` to install, since docker.io is only maintained by third-party community, and its version for Ubuntu 14 is way too old.

```bash
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common -y
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo apt-key fingerprint 0EBFCD88
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install docker-ce=18.06.1~ce~3-0~ubuntu -y
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
```

#### Weave

On the first node (say, node-0), install weave and launch it:

```bash
sudo curl -L git.io/weave -o /usr/local/bin/weave && sudo chmod a+x /usr/local/bin/weave
weave
weave launch
eval $(weave env)
```

On other nodes (say, node-1), install weave and launch to the first node:

```bash
sudo curl -L git.io/weave -o /usr/local/bin/weave && sudo chmod a+x /usr/local/bin/weave
weave
weave launch 128.110.155.2    # which is the ip addr of the first node
eval $(weave env)
```



### Freeflow

Reference: [Microsoft Freeflow GitHub](https://github.com/microsoft/Freeflow)

#### Install Mellanox OFED on the host

One thing we found missing in their document is, we need to firstly install Mellanox OFED on the hosts (nodes). We are using [Mellanox OFED 4.0-2.0.0.1](https://www.mellanox.com/products/infiniband-drivers/linux/mlnx_ofed) (the version that Freeflow development team was using).

On each node:

```bash
cd ~ && wget http://www.mellanox.com/downloads/ofed/MLNX_OFED-4.0-2.0.0.1/MLNX_OFED_LINUX-4.0-2.0.0.1-ubuntu14.04-x86_64.tgz
tar -xzvf /users/jw/MLNX_OFED_LINUX-4.0-2.0.0.1-ubuntu14.04-x86_64.tgz
sudo mv ./MLNX_OFED_LINUX-4.0-2.0.0.1-ubuntu14.04-x86_64/ /

sudo echo 'deb file:/MLNX_OFED_LINUX-4.0-2.0.0.1-ubuntu14.04-x86_64/DEBS ./' > /etc/apt/sources.list.d/mlnx_ofed.list
sudo wget -qO - http://www.mellanox.com/downloads/ofed/RPM-GPG-KEY-Mellanox | apt-key add -
sudo apt-get update
sudo apt-get install -y mlnx-ofed-all infiniband-diags
```

To test RDMA on host, try `ibstat`, `ib_write_bw`, and `ib_write_lt`.

#### Create Freeflow Router (a.k.a FFR)

We need to create 1 FFR container for each node, and then get into the container to make some compilations.

On the host:

```bash
docker run -itd --name router1 --net host -e HOST_IP=`hostname -i` -e "FFR_NAME=router1" -e "LD_LIBRARY_PATH=/usr/lib/:/usr/local/lib/:/usr/lib64/" -v /sys/class/:/sys/class/ -v /freeflow:/freeflow -v /dev/:/dev/ -v /MLNX_OFED_LINUX-4.0-2.0.0.1-ubuntu14.04-x86_64/:/MLNX_OFED_LINUX-4.0-2.0.0.1-ubuntu14.04-x86_64/ --privileged ubuntu:14.04 /bin/bash
docker exec -it router1 bash
```

In the container:

```bash
# install mlnx-ofed
apt update -y
apt install -y curl wget less git dh-autoreconf autoconf vim
echo 'deb file:/MLNX_OFED_LINUX-4.0-2.0.0.1-ubuntu14.04-x86_64/DEBS ./' > /etc/apt/sources.list.d/mlnx_ofed.list
wget -qO - http://www.mellanox.com/downloads/ofed/RPM-GPG-KEY-Mellanox | apt-key add -
apt-get update -y
apt-get install -y mlnx-ofed-all

# build Freeflow code
cd ~ && git clone https://github.com/microsoft/Freeflow
cd ~/Freeflow/ && ./build-router.sh
```

Back to the host, restart container to run the router:

```bash
docker stop router1 && docker start router1
docker exec -d router1 bash ~/Freeflow/ffrouter/router router1
```

#### Create Freeflow Client (a.k.a FFC)

We could create 1 or multiple FFC containers on each host, and inside the container you can run whatever you want. But first thing is to compile the Freeflow code inside FFC.

On each host:

```bash
docker run --name rdmaclient --net weave -e "FFR_NAME=router1" -e "FFR_ID=10" -e "LD_LIBRARY_PATH=/usr/lib" -e --ipc=container:router1 -v /sys/class/:/sys/class/ -v /freeflow:/freeflow -v /dev/:/dev/ -v /MLNX_OFED_LINUX-4.0-2.0.0.1-ubuntu14.04-x86_64/:/MLNX_OFED_LINUX-4.0-2.0.0.1-ubuntu14.04-x86_64/ --privileged --device=/dev/infiniband/uverbs0 --device=/dev/infiniband/rdma_cm -it -d ubuntu:14.04 /bin/bash
docker exec -it rdmaclient bash
```

In the container:

```bash
# install mlnx-ofed and other dependencies
apt update -y
apt install -y curl wget less git dh-autoreconf autoconf vim perftest infiniband-diags
echo 'deb file:/MLNX_OFED_LINUX-4.0-2.0.0.1-ubuntu14.04-x86_64/DEBS ./' > /etc/apt/sources.list.d/mlnx_ofed.list
wget -qO - http://www.mellanox.com/downloads/ofed/RPM-GPG-KEY-Mellanox | apt-key add -
apt-get update -y
apt-get install -y mlnx-ofed-all libnl-3-200 libnl-3-200-dbg libnl-cli-3-200 libnl-cli-3-dev libnl-doc

# build Freeflow code
cd ~ && git clone https://github.com/microsoft/Freeflow

## build libmlx modified by Freeflow
cd ~/Freeflow/libraries/libmlx4-1.2.1mlnx1/
./autogen.sh
./configure CFLAGS="-g -w"
make && make install

## build libmempool
cd ~/Freeflow/libmempool
make && make install

## build libibverbs modified by Freeflow
cd ~/Freeflow/libraries/libibverbs-1.2.1mlnx1/
./autogen.sh
./configure CFLAGS="-g -w"
# using ignore flag, since the compilation of "examples" may fail, and we actually don't need those parts
make -i
make install -i

## build librdmacm modified by Freeflow
cd ~/Freeflow/libraries/librdmacm-1.1.0mlnx/
./autogen.sh
./configure CFLAGS="-g -w"
# using ignore flag, since the compilation of "examples" may fail, and we actually don't need those parts
make -i
make install -i
```

By using the `-i` flag while compiling, there could be some error messages on "example" compilation failures, and we can simply ignore those.

Let's say, now we have `mlx4_0` device activated on our machine (use `ibstat` to check it), and the IP address of the client container on node 0 is `10.32.0.1`. Then the following step is to test the client, to see if its correctly compiled.

On **node-0** client container:

```bash
ib_write_bw -a -d mlx4_0
```

On **node-1** client container:

```bash
ib_write_bw -a -F 10.32.0.1 -d mlx4_0 --report_gbits
```

These are supposed to fail, since we did not modify the map in the router. **Now change the router and recompile the router**.

#### Update FFR

On **each node**:

modify inside the `router1` container

```sh
cp ~/Freeflow/ffrouter/ffrouter.cpp ~/Freeflow/ffrouter/ffrouter.cpp.bak
cp ~/Freeflow/ffrouter/ffrouter.h ~/Freeflow/ffrouter/ffrouter.h.bak
sed -i '215i\    this->vip_map["10.32.0.1"] = "128.110.155.2";   // node 0 - rdmaclient' ~/Freeflow/ffrouter/ffrouter.cpp
sed -i '215i\    this->vip_map["10.44.0.0"] = "128.110.155.14";  // node 1 - rdmaclient' ~/Freeflow/ffrouter/ffrouter.cpp
sed -i '76c\    "128.110.155.2",   // node 0' ~/Freeflow/ffrouter/ffrouter.h
sed -i '77c\    "128.110.155.14",  // node 1' ~/Freeflow/ffrouter/ffrouter.h
cd ~/Freeflow/ && ./build-router.sh
```

back to host, run the router:

```bash
docker stop router1 && docker start router1
docker exec -d router1 bash ~/Freeflow/ffrouter/router router1
```

On **node-0** client container:

```bash
ib_write_bw -a -d mlx4_0
```

On **node-1** client container:

```bash
ib_write_bw -a -F 10.32.0.1 -d mlx4_0 --report_gbits
```

This step is supposed to success, but still failed now, and is where we are blocked at. Try `ibstat` command, and we can find a tag called "Port GUID" for each device. Directly on the host, Port GUID is a hex number with a random value, which should be correct. But inside those client containers, Port GUID  value is all zero. This zero-value issue could be the major problem that blocks us, and we do not have a solution on it yet.


## 9. Containerized SRIOV RDMA Setup attempts and lessons learned
Our goal is to achieve Lustre with RDMA, and we have achieved containerized Lustre. So the first step is realize RDMA between virtual machines. With SRIOV plugin, we are able to do RDMA communication between containers. Beause of the time constraint, we haven't achieve Lustre with RDMA yet which will be a future work. 


Before we proceed Containerized SRIOV RDMA setup, bare metal environment need to be setup for RDMA environment.
You can either setup a kubernetes cluster and deploy the kubernetes rdma sriov plugin container image or directly start a container with sriov plugin.
### Kubernetes cluster with SRIOV container image
Create a kubernetes cluster with master and worker nodes. Please follow step 2.

Kubetnetes cluster with SRIOV plugin image from Github. https://github.com/Mellanox/k8s-rdma-sriov-dev-plugin

`$ git clone https://github.com/Mellanox/k8s-rdma-sriov-dev-plugin`

Modify 'k8s-rdma-sriov-dev-plugin/example/device-plugin.yaml'

Change `apiVersion: extensions/v1beta1`

add
```sh
spec:
   selector:
     matchLabels:
      name: rdma-sriov-dp-ds
```

Create ConfigMap:

`$ kubectl create -f example/sriov/rdma-sriov-node-config.yaml`

Deploy device plugin:

`$kubectl create -f example/device-plugin.yaml`

Create Test pod:

`$ kubectl create -f example/sriov/test-sriov-pod.yaml`

The image is Centos, following steps to setup RDMA environment:
```sh
yum -y groupinstall "Infiniband Support"
sudo dracut -f
sudo systemctl enable rdma
sudo yum install rdma libocrdma libibverbs-utils perftest
systemctl start rdma
sudo systemctl start rdma
sudo systemctl enable rdma
```
Install Mellanox Firmware Tools (MFT):
Please follow https://www.mellanox.com/products/adapter-software/firmware-tools


### Running container with SRIOV image
Install docker-ce:
```sh      
sudo dnf install 'dnf-command(config-manager)'                    
sudo dnf config-manager --add-repo=https://download.docker.com/linux/centos/docker-ce.repo    
sudo dnf install https://download.docker.com/linux/centos/7/x86_64/stable/Packages/containerd.io-1.2.6-3.3.el7.x86_64.rpm
sudo dnf install docker-ce                     
sudo systemctl enable docker              
sudo systemctl start docker  
```
Pull image:

`$ sudo docker run -itd --net host -e “FFR_NAME=router1” -e “LD_LIBRARY_PATH=/usr/lib/:/usr/local/lib/:/usr/lib64/” -v /sys/class/:/sys/class/ -v /freeflow:/freeflow -v /dev/:/dev/ -v /MLNX_OFED_LINUX-5.1-2.5.8.0-ubuntu16.04-x86_64/:/MLNX_OFED_LINUX-5.1-2.5.8.0-ubuntu16.04-x86_64/ --privileged ubuntu:16.04 /bin/bash`

The image has already have MLNX_OFED installed. If not please use this link 'https://docs.mellanox.com/display/OFEDv512580/Installing+Mellanox+OFED'

Setup RDMA environment:
```sh
apt update
sudo apt install rdma-core
apt-get install libibverbs-dev
apt-get install libmlx4-1 libmlx5-1 ibutils rdmacm-utils libibverbs1 ibverbs-utils perftest infiniband-diags
```
Install MFT:
https://community.mellanox.com/s/article/getting-started-with-mellanox-firmware-tools--mft--for-linux

### Test the environment
```sh
mst start
mst status -v
ibstat
ibv_devices
```

To do pingpong test:
```sh
ibv_rc_pingpong -g 0 -d <NIC device name> -i 1
ibv_rc_pingpong -d mlx5_0 -g 0 <server IP address>
```

To do Infiniabnd RDMA performance test:
https://github.com/linux-rdma/perftest
