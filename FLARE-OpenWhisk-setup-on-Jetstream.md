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



