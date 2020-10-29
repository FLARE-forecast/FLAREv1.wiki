# Overview

This document describes how to deploy an OpenWhisk setup on Jetstream from scratch. This setup serves as a starting point, with one node hosting the OpenWhisk controller and invoker, and another node hosting CouchDB and a git server. It follows the documentation for deployment of OpenWhisk using ansible.

The two nodes are setup as follows:

## Front-end
m1.medium instance, with 70GB volume, a floating public IP address and a security group that allows incoming ssh (for management) and https (for OpenWhisk events). 

Terminology:  
host name: flare-frontend  
Public IP address: PubIP  
Private IP address: PrivateIP_frontend  

## Storage
m1.small instance, with 50GB volume, a private IP address and default security group

Terminology:  
host name: flare-storage  
Private IP address: PrivateIP_storage  

Private network/subnet on Jetstream:  
Network: flarenet  
Associated subnet: flaresubnet  
Subnet: 10.1.1.0/24  
Gateway: 10.1.1.1  

# Obtain Jetstream API Access

[Contact XSEDE to request access to Jetstream API, following the guidelines](https://iujetstream.atlassian.net/wiki/spaces/JWT/pages/39682057/Using+the+Jetstream+API)

[Review documentation on API access](https://iujetstream.atlassian.net/wiki/spaces/JWT/pages/31391748/After+API+access+has+been+granted)

# Deploy flare-frontend instance (using Horizon GUI)

To avoid repeating documentation, [refer to this page and follow the steps there to create a network, security group, and instance using the Horizon GUI. Before you start the steps in the document below to deploy an instance for your cluster front-end, make note of the following:](https://iujetstream.atlassian.net/wiki/spaces/JWT/pages/44826638/Using+the+OpenStack+Horizon+GUI+Interface). 

* When launching an instance, select Ubuntu 18.04 from the list of JS-API-Featured
* Select the m1.small flavor, and give it a 70GB volume
* Leave the default settings (create new volume: YES; delete volume on instance delete: NO)
* Name this instance “flare-frontend”
* As part of the process, you need to create a network. Call it “flarenet”. You may use the default 10.1.1.0/24 subnet (call it “flaresubnet”) with 10.1.1.1 as gateway address. 
* You will also need to request a floating public IP address, so the cluster has a stable public address for the OpenWhisk NGINX server. We’ll refer to this floating IP address as Pub_IP in the rest of the documentation; it will look something like 129.114.x.y (depending on what Jetstream public network you’re assigned)
* When creating security rules, ensure that you also add https, in addition to ssh and icmp as per the instructions
* After the flare-frontend instance is running, use the “Actions” drop-down to assign the floating IP address PubIP 

If all goes well, at the end of the process you should be able to ssh into your deployed instance with the key you provided:

ssh -i your_private_key ubuntu@Pub_IP

# Deploy flare-storage instance (using Horizon GUI)

Now you will deploy another instance that will serve as a storage node, hosting CouchDB and Git. This instance does *not* use a public IP address. 

Follow steps similar to the ones you used for the front-end, except:

* Give it a volume of 50GB in size
* Add the “flarenet”/“flaresubnet” network you created earlier, but *do not* assign a floating IP
* Leave the default security group
* Name this instance  “flare-storage”

Once the instance is deployed, you should be able to see both flare-frontend and flare-storage in the Horizon GUI under Project->Compute->Instances

Check and take note of the three IP addresses you see - you will need them later:

* PrivateIP_Frontend (a private address, looks like 10.1.1.xx) bound to flare-frontend
* PubIP (a public address, looks like e.g. 129.114.xx.yy) also bound to flare-frontend
* PrivateIP_Storage (it also looks like 10.1.1.xx), bound to flare-storage. You will not be able to ssh to this node from the public Internet, but you can ssh into flare-storage from flare-frontend

# Initial configuration of flare-frontend (using terminal+ssh)

ssh into the front-end from your computer, and install dependences including Docker:

```
ssh -i your_private_key ubuntu@Pub_IP
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install curl git python-pip python-setuptools build-essential libssl-dev libffi-dev python-dev software-properties-common
sudo pip install ansible==2.5.2
sudo pip install jinja2==2.9.6
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository  "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt update
sudo apt-get install docker-ce docker-ce-cli containerd.io
sudo groupadd -f docker
sudo usermod -a -G docker $USER
```

Logout from flare-frontend, and upload the ssh private key you configured in the previous step to flare-frontend using sftp:

```
sftp -i your_private_key ubuntu@Pub_IP
sftp> cd .ssh
sftp> put your_private_key 
sftp> quit
```

Log back in to the flare-frontend and rename/chmod the key you just uploaded so you can ssh into flare-storage without password:

```
ssh -i your_private_key ubuntu@Pub_IP
cd .ssh
mv your_private_key id_rsa
chmod 600 id_rsa
```

## Sanity check:

Check that docker is running with 

```
docker ps
```

The command should work (but should not see no containers running yet)

Check that you can log in to flare-storage, from flare-frontend, without a password:

```
ssh PrivateIP_Storage
```



