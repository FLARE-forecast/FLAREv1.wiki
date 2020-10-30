# Overview

This document describes how to deploy an OpenWhisk setup on Jetstream from scratch. This setup serves as a starting point, with one node hosting the OpenWhisk controller and invoker, and another node hosting CouchDB and a git server. It follows the documentation for deployment of OpenWhisk using ansible.

The two nodes are setup as follows:

## Front-end
m1.medium instance, with 70GB volume, a floating public IP address and a security group that allows incoming ssh (port 22 for management), icmp (for pings), http and https (ports 80 and 443, for the OpenWhisk event API). 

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

# Initial configuration of flare-storage for ssh access (using terminal+ssh)

** make sure you are logged in via ssh into flare-storage

Update and install dependences and Docker:

```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install curl git python-pip python-setuptools build-essential libssl-dev libffi-dev python-dev software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository  "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt update
sudo apt-get install docker-ce docker-ce-cli containerd.io
sudo groupadd -f docker
sudo usermod -a -G docker $USER
```

# CouchDB configuration of flare-storage for ssh access (using terminal+ssh)

Here we will install CouchDB on flare-storage. It can also be installed as a Docker container, but we’ll stick to a host install.

In a terminal in flare-storage:

```
sudo apt-get install -y apt-transport-https gnupg ca-certificates
curl -L https://couchdb.apache.org/repo/bintray-pubkey.asc | sudo apt-key add -
echo "deb https://apache.bintray.com/couchdb-deb bionic main" | sudo tee -a /etc/apt/sources.list.d/couchdb.list
sudo apt-get update
sudo apt-get install couchdb -y
```

A text screen will pop up:

* Click Ok
* Then select Standalone, Ok
* Then enter your PrivateIP_Storage private address (it will look like 10.1.1.xx, as per above) as the interface to bind
* Click Ok
* Enter a strong password for your CouchDB admin. **Don't use special characters, though, as it can create problems with command-line arguments later on.** We’ll call this CouchDB_pwd in the rest of the document

## Start CouchDB:

```
sudo service couchdb start
```

## Sanity check that CouchDB is listening:

```
curl PrivateIP_Storage:5984/_node/_local/_config/ -u admin
```

## Set the reduce_limit as per OpenWhisk recommendation:

```
curl -X PUT http://PrivateIP_Storage:5984/_node/_local/_config/query_server_config/reduce_limit -d '"false"' -u admin
```

## Restart CouchDB:

```
sudo service couchdb restart
```

## Sanity check 

Check that you can access the database by issuing, from flare-frontend (not flare-storage):

```
curl PrivateIP_Storage:5984
```

You should see an output like:

```
{"couchdb":"Welcome","version":"3.1.1","git_sha":"ce596c65d","uuid":"0faXXXXXXX91","features":["access-ready","partitioned","pluggable-storage-engines","reshard","scheduler"],"vendor":{"name":"The Apache Software Foundation"}}
```


# Install OpenWhisk on flare-frontend (using terminal+ssh):

**Make sure you are logged in to flare-frontend (not flare-storage)**

Clone the OpenWhisk repository and perform initial setup, using the provided setup script:

```
cd
git clone https://github.com/openwhisk/openwhisk.git
cd openwhisk
cd tools/ubuntu-setup && ./all.sh
```

Configure OpenWhisk to use the CouchDB instance you just set up - make sure to replace StorageIP and CouchDB_pwd appropriately:

```
cd ~/openwhisk/ansible
export OW_DB=CouchDB
export OW_DB_PROTOCOL=http
export OW_DB_HOST=PrivateIP_Storage
export OW_DB_PORT=5984
export OW_DB_USERNAME=admin
export OW_DB_PASSWORD=CouchDB_pwd
```

## Configure ansible with the private IP address of flare-frontend

By default, ansible uses the 172.17.0.1 Docker interface address. Let’s change that to PrivateIP_Frontend instead, as we will eventually add more invoker nodes in the private network

```
cd ~/openwhisk/ansible
vi environments/local/hosts.j2.ini
```

Replace *all* instances of 172.17.0.1 with your PrivateIP_Frontend  (again, it looks like 10.1.1.xx), and save

## Perform initial ansible setup:

```
cd ~/openwhisk/ansible
ansible-playbook setup.yml
```

Check that the file db_local.ini is populated with the variables for CouchDB as configured above - in particular, double-check the password is correct:

cat db_local.ini
[db_creds]
db_provider=CouchDB
db_username=admin
db_password=CouchDB_pwd
db_protocol=http
db_host=PrivateIP_Storage
db_port=5984


## Change the maximum run time of containers 

FLARE containers can run for longer than the default of 5 minutes. Let's set a generous timeout:

```
vi ~/openwhisk/common/scala/src/main/resources/application.conf +394
```

scroll down and change the time-limit max to 500 m (should be line 432), and save:

```
    time-limit {
        min = 100 ms
        max = 500 m
        std = 1 m
    }
```

# Finish OpenWhisk install and deploy

Some of these steps may take several minutes...

## Install nodejs and npm, as prerequisites for OpenWhisk:

```
curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
sudo apt-get install -y nodejs
```

## Run the pre-requisites ansible playbook

```
cd ~/openwhisk/ansible
ansible-playbook prereq.yml
```

## Run Gradle

```
cd ~/openwhisk
./gradlew distDocker
```

## Initialize and clear the database

** These two ansible playbooks (initdb, wipe) should only be activated the first time you install the cluster, or you will lose data!!!

```
cd ~/openwhisk/ansible
ansible-playbook initdb.yml
ansible-playbook wipe.yml
```

## Deploy OpenWhisk containers

You will need to repeat these four steps after a reboot to deploy OpenWhisk

```
cd ~/openwhisk/ansible
ansible-playbook openwhisk.yml
ansible-playbook postdeploy.yml
ansible-playbook apigateway.yml
ansible-playbook routemgmt.yml
```


Now you should see all the containers running - docker ps should show containers for redis, kafka, apigateway, zookeeper, nginx, etc:

```
CONTAINER ID        IMAGE                                 COMMAND                  CREATED              STATUS              PORTS                                                                                                 NAMES
39821871f84a        openwhisk/action-nodejs-v10:nightly   "docker-entrypoint.s…"   About a minute ago   Up About a minute   8080/tcp                                                                                              wsk00_12_prewarm_nodejs10
fd243538e53b        openwhisk/apigateway:nightly          "/usr/bin/dumb-init …"   9 minutes ago        Up 9 minutes        80/tcp, 8423/tcp, 0.0.0.0:9000->9000/tcp, 0.0.0.0:9001->8080/tcp                                      apigateway
55c8dca89186        redis:4.0                             "docker-entrypoint.s…"   10 minutes ago       Up 10 minutes       0.0.0.0:6379->6379/tcp                                                                                redis
fc5979aec02c        nginx:1.19                            "/docker-entrypoint.…"   22 minutes ago       Up 22 minutes       0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp                                                              nginx
cf6c3791bc17        whisk/invoker:latest                  "/bin/sh -c 'exec /i…"   22 minutes ago       Up 22 minutes       0.0.0.0:17000->17000/tcp, 0.0.0.0:18000->18000/tcp, 0.0.0.0:12001->8080/tcp                           invoker0
16289d9747e2        whisk/controller:latest               "/bin/sh -c 'exec /i…"   28 minutes ago       Up 28 minutes       0.0.0.0:15000->15000/tcp, 0.0.0.0:16000->16000/tcp, 0.0.0.0:8000->2551/tcp, 0.0.0.0:10001->8080/tcp   controller0
ea7f490a7f77        wurstmeister/kafka:2.12-2.3.1         "start-kafka.sh"         29 minutes ago       Up 29 minutes       0.0.0.0:9072->9072/tcp, 0.0.0.0:9093->9093/tcp                                                        kafka0
4f1f60c4c74f        zookeeper:3.4                         "/docker-entrypoint.…"   29 minutes ago       Up 29 minutes       0.0.0.0:2181->2181/tcp, 0.0.0.0:2888->2888/tcp, 0.0.0.0:3888->3888/tcp                                zookeeper0
```

# Install wsk OpenWhisk command-line interface (CLI)

Still on flare-frontend:

```
cd 
git clone https://github.com/apache/openwhisk-cli.git
cd openwhisk-cli
./gradlew compile -PbuildPlatforms=linux-386
```

Copy the ask binary to /usr/local/bin and set variables to use it:

```
sudo cp ~/openwhisk-cli/build/linux-386/wsk /usr/local/bin/wsk
cp ~/openwhisk-cli/build/linux-386/wsk ~/openwhisk/bin/wsk
wsk property set --apihost PrivateIP_Frontend
wsk property set --auth `cat ~/openwhisk/ansible/files/auth.guest`
```

And you can test the wsk CLI and run a simple task:

```
wsk -i action invoke /whisk.system/utils/echo -p message hello --result
```

If all goes well, you should see:

```
{
    "message": "hello"
}
```

# Use wskadmin to delete guest user and create FLARE user

The installation process creates a user account in the "guest" namespace:

```
cd ~/openwhisk/tools/admin
./wskadmin user list guest -a
```

Let us create a new user, FLARE, in a new namespace, FLARE:

```
./wskadmin user create FLARE -ns FLARE
./wskadmin user list FLARE -a
```

Now let's set the wsk CLI authentication key for this user; replace the argument after --auth with the key created for the FLARE user above:

```
wsk property set --auth XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX:YYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYY
```

Now you should be able to issue wsk commands as FLARE:

```
wsk property get --auth
wsk -i action invoke /whisk.system/utils/echo -p message hello --result
```

And you can delete the default guest account:

```
./wskadmin user delete guest -ns guest
```


# Deploy Gitlab container on flare-storage

Create a directory to store gitlab data on flare-storage, and deploy the container. **Note: this maps port 2289 to the ssh port 22 for this container, to avoid conflict with the host's port 22:

```bash
cd
mkdir gitlab
export GITLAB_HOME=/home/ubuntu/gitlab
docker run --detach \
  --hostname gitlab.flare \
  --publish 443:443 --publish 80:80 --publish 2289:22 \
  --name gitlab \
  --restart always \
  --volume $GITLAB_HOME/config:/etc/gitlab \
  --volume $GITLAB_HOME/logs:/var/log/gitlab \
  --volume $GITLAB_HOME/data:/var/opt/gitlab \
  gitlab/gitlab-ee:latest
```

Log in to the gitlab container and configure ssh port:

```bash
docker exec -it gitlab /bin/bash
# edit this configuration file
vi /etc/gitlab/gitlab.rb +593
# uncomment and set port to 2289, save the file
gitlab_rails['gitlab_shell_ssh_port'] = 2289
# reconfigure gitlab
gitlab-ctl reconfigure
# exit the container
exit
```

Now go back to your client computer and set up an SSH tunnel from a local port 9999 to the GitLab container's port 80 on flare-storage, so you can connect to the GitLab web interface from your browser:

```bash
ssh -i your_private_key -L:9999:PrivateIP_Storage:80 ubuntu@PubIP
```

Open your browser to localhost:9999 and you will see a GitLab web page requesting you set a password for the gitlab "root" username.

Select a strong password for your GitLab server's root user. Make sure you can log in back using the Web interface.

# Install the OpenWhisk alarm package

Back to the flare-frontend node, let's install the alarm package, which creates timer events.

[Please refer to this documentation](Install-alarm-package-in-Openwhisk)

# Configure SSL certificates

TBD

# Add invoker nodes

TBD



