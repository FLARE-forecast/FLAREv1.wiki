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


## Change the maximum run time and memory of containers 

FLARE containers can run for longer than the default of 5 minutes. Let's set a generous timeout:

```
vi ~/openwhisk/common/scala/src/main/resources/application.conf +394
```

scroll down and change the time-limit max to 500 m (should be line 432) and max memory to 4GB, and save:

```
    time-limit {
        min = 100 ms
        max = 500 m
        std = 1 m
    }

    # action memory configuration
    memory {
        min = 128 m
        max = 4096 m
        std = 256 m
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

Now we will configure SSL for the public API endpoint, so that our OpenWhisk cluster can receive requests from sites such as github. 

## Roadmap

We'll use letsencrypt to get a free certificate. letsencrypt requires that a web server successfully responds to a challenge in order to issue a short-term certificate; this is a little tricky, as the OpenWhisk nginx server is not configured to do that. Instead, the instructions below deploy a **temporary nginx server** configured to respond to letsencrypt challenge. We then copy the certificates over to the OpenWhisk nginx server and restart it. [These instructions are adapted from here](https://www.humankode.com/ssl/how-to-set-up-free-ssl-certificates-from-lets-encrypt-using-docker-and-nginx)

## Setup temporary nginx for first certificate request:

Let's kill our existing nginx and apigateway containers:

```
docker kill nginx
docker kill apigateway
```

## Create configuration files for temporary nginx server

Note: for this, you will need to find out the domain name that is mapped to your flare-frontend's PubIP. You can find this out by running: 

```
nslookup PubIP
```

It should look like this (replacing XXX, YYY, ZZZ, WWW with numbers which match the PubIP address) js-XXX-YYY-ZZZ-WWW.jetstream-cloud.org

Create a configuration file in this path:

```
sudo mkdir -p /docker/letsencrypt-docker-nginx/src/letsencrypt/letsencrypt-site

sudo vi /docker/letsencrypt-docker-nginx/src/letsencrypt/nginx.conf
#
# here is the nginx.conf contents - make sure you set your domain name properly
#
server {
    listen 80;
    listen [::]:80;
    server_name js-XXX-YYY-ZZZ-WWW.jetstream-cloud.org www.js-XXX-YYY-ZZZ-WWW.jetstream-cloud.org;

    location ~ /.well-known/acme-challenge {
        allow all;
        root /usr/share/nginx/html;
    }

    root /usr/share/nginx/html;
    index index.html;
}
```

Next, create an index.html file for testing:

```
sudo vi /docker/letsencrypt-docker-nginx/src/letsencrypt/letsencrypt-site/index.html
#
# This is the index.html file
#
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Let's Encrypt First Time Cert Issue Site</title>
</head>
<body>
    <h1>Oh, hai there!</h1>
    <p>
        This is the temporary site that will only be used for the very first time SSL certificates are issued by Let's Encrypt's
        certbot.
    </p>
</body>
</html>
```

## Run temporary nginx container

Before running the Certbot command, spin up a Nginx container in Docker to ensure the temporary Nginx site is up and running

```
docker run --name letsencrypt-nginx-container -v /docker/letsencrypt-docker-nginx/src/letsencrypt/nginx.conf:/etc/nginx/conf.d/default.conf -v /docker/letsencrypt-docker-nginx/src/letsencrypt/letsencrypt-site:/usr/share/nginx/html -p 80:80 -d nginx
```

Go to your browser and check that you can connect to the test page (html content above) at:

http://js-XXX-YYY-ZZZ-WWW.jetstream-cloud.org

## Staging trial run to see if certbot works

Now let’s do a staging run to test the letsencrypt container - again make sure to replace the domain name:

```
sudo docker run -it --rm \
-v /docker-volumes/etc/letsencrypt:/etc/letsencrypt \
-v /docker-volumes/var/lib/letsencrypt:/var/lib/letsencrypt \
-v /docker/letsencrypt-docker-nginx/src/letsencrypt/letsencrypt-site:/data/letsencrypt \
-v "/docker-volumes/var/log/letsencrypt:/var/log/letsencrypt" \
certbot/certbot \
certonly --webroot \
--register-unsafely-without-email --agree-tos \
--webroot-path=/data/letsencrypt \
--staging \
-d js-XXX-YYY-ZZZ-WWW.jetstream-cloud.org 
```

If all goes well, you should see a message:

```
IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/js-XXX-YYY-ZZZ-WWW.jetstream-cloud.org/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/js-XXX-YYY-ZZZ-WWW.jetstream-cloud.org/privkey.pem
   Your cert will expire on 2021-01-28. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot
   again. To non-interactively renew *all* of your certificates, run
   "certbot renew"
```

## Obtain live certificate

If the staging command executed successfully, execute the command to return a live certificate

```
sudo rm -rf /docker-volumes/
```

And then request a production certificate: (note that it's a good idea to supply your email address so that Let's Encrypt can send expiry notifications)

```
sudo docker run -it --rm \
-v /docker-volumes/etc/letsencrypt:/etc/letsencrypt \
-v /docker-volumes/var/lib/letsencrypt:/var/lib/letsencrypt \
-v /docker/letsencrypt-docker-nginx/src/letsencrypt/letsencrypt-site:/data/letsencrypt \
-v "/docker-volumes/var/log/letsencrypt:/var/log/letsencrypt" \
certbot/certbot \
certonly --webroot \
--email youremail@domain.com --agree-tos --no-eff-email \
--webroot-path=/data/letsencrypt \
-d js-XXX-YYY-ZZZ-WWW.jetstream-cloud.org 
```

If all goes well, you’ll see a message:

```
IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/js-129-114-104-10.jetstream-cloud.org/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/js-129-114-104-10.jetstream-cloud.org/privkey.pem
   Your cert will expire on 2021-01-28. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot
   again. To non-interactively renew *all* of your certificates, run
   "certbot renew"
```

## Kill off the temporary nginx container:

```
docker kill letsencrypt-nginx-container
docker rm letsencrypt-nginx-container
```

## Copy certificate/key and update nginx configuration

Copy the fullchain.pem and privkey.pem obtained from certbot to openwhisk/ansible/roles/nginx/files

```
sudo cp /docker-volumes/etc/letsencrypt/live/js-129-114-104-10.jetstream-cloud.org/fullchain.pem ~/openwhisk/ansible/roles/nginx/files/
sudo chown ubuntu.ubuntu ~/openwhisk/ansible/roles/nginx/files/fullchain.pem
sudo cp /docker-volumes/etc/letsencrypt/live/js-129-114-104-10.jetstream-cloud.org/privkey.pem ~/openwhisk/ansible/roles/nginx/files/
sudo chown ubuntu.ubuntu ~/openwhisk/ansible/roles/nginx/files/privkey.pem
```

Update the nginx certificate section on line number 235 & 236 in file ~/openwhisk/ansible/group_vars/all to our certificate name

```
vi ~/openwhisk/ansible/group_vars/all +235
#
# replace these
#
cert: "{{ nginx_ssl_server_cert | default('fullchain.pem') }}"
key: "{{ nginx_ssl_server_key | default('privkey.pem') }}"
```

## Restart OpenWhisk

```
cd ~/openwhisk/ansible
ansible-playbook setup.yml
ansible-playbook openwhisk.yml
ansible-playbook postdeploy.yml
ansible-playbook apigateway.yml
ansible-playbook routemgmt.yml
```

## Check that it all works

From a browser, open: https://js-XXX-YYY-ZZZ-WWW.jetstream-cloud.org


# Renew letsencrypt certificate

The letsencrypt certificates have a relatively short lifetime. To regenerate them, we need to take the following actions:

1. kill the OpenWhisk nginx container  
2. bring up a temporary nginx container that we'll need to accept the letsencrypt challenge
3. bring up a temporary certbot container to request a renewal
4. copy the renewed certificates over to the OpenWhisk nginx container
5. kill the temporary letsencrypt container
6. restart the OpenWhisk cluster

## Kill OpenWhisk nginx container

```
docker kill nginx
docker kill apigateway
```

## Prepare configuration for temporary nginx container

*NOTE* These steps are needed only *the first time* doing a renewal:

```
sudo mkdir -p /docker-volumes/data/letsencrypt
cd /docker/letsencrypt-docker-nginx/src/letsencrypt/
cp nginx.conf nginx-renewal.conf
vi nginx-renewal.conf
#
# copy this into nginx-renewal.conf, replacing the names appropriately, and save
#
server {
    listen 80;
    listen [::]:80;
    server_name js-XXX-YYY-ZZZ-WWW.jetstream-cloud.org www.js-XXX-YYY-ZZZ-WWW.jetstream-cloud.org;

    location ~ /.well-known/acme-challenge {
        allow all;
        root /data/letsencrypt;
    }
}
```

## Deploy temporary nginx container

```
docker run --rm --name letsencrypt-nginx-container-renew -v /docker/letsencrypt-docker-nginx/src/letsencrypt/nginx-renewal.conf:/etc/nginx/conf.d/default.conf -v /docker-volumes/data/letsencrypt:/data/letsencrypt -p 80:80 -d nginx
```

## Deploy temporary certbot container

The example above is for a dry-run, so you can check that the renewal process works:

```
docker run --rm -it --name certbot -v "/docker-volumes/etc/letsencrypt:/etc/letsencrypt" -v "/docker-volumes/var/lib/letsencrypt:/var/lib/letsencrypt" -v "/docker-volumes/data/letsencrypt:/data/letsencrypt" -v "/docker-volumes/var/log/letsencrypt:/var/log/letsencrypt" certbot/certbot renew --webroot -w /data/letsencrypt --dry-run
```

To do the actual renewal, remove the --dry-run option

## Copy certificate and private key

```
sudo cp /docker-volumes/etc/letsencrypt/live/js-XXX-YYY-ZZZ-WWW.jetstream-cloud.org/fullchain.pem ~/openwhisk/ansible/roles/nginx/files/fullchain.pem
sudo chown ubuntu.ubuntu ~/openwhisk/ansible/roles/nginx/files/fullchain.pem
sudo cp /docker-volumes/etc/letsencrypt/live/js-XXX-YYY-ZZZ-WWW.jetstream-cloud.org/privkey.pem ~/openwhisk/ansible/roles/nginx/files/privkey.pem
sudo chown ubuntu.ubuntu ~/openwhisk/ansible/roles/nginx/files/privkey.pem
```

## Kill temporary nginx container

```
docker kill letsencrypt-nginx-container-renew
```

## Restart OpenWhisk

```
cd ~/openwhisk/ansible
ansible-playbook setup.yml
ansible-playbook openwhisk.yml
ansible-playbook postdeploy.yml
ansible-playbook apigateway.yml
ansible-playbook routemgmt.yml
```


# Configure GitHub to issue Webhook/API calls

[Instructions adapted from this 
document](https://github.com/apache/openwhisk-catalog/blob/master/packages/github/README.md)

## Create access token (using browser/GitHub)

[First, create a personal access token with the GitHub account](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/creating-a-personal-access-token)

** Make sure you copy and paste the token to a password manager - treat it like a password! You'll need to generate a new one if you lose it

While generating your personal access token, give it any available name (e.g. FLARE). Be sure to select the following scopes, which will allow you to use wsk to register an event on GitHub that will fire every time there is a commit to a repository:

* repo: repo:status to allow access to commit status
* admin:repo_hook: write:repo_hook to allow the feed action to create your webhook

## Create OpenWhisk trigger (using ssh/flare-frontend)

On flare-frontend, create a trigger for the GitHub push event type by using the myGit/webhook feed. 

First, create a package binding that is configured for your GitHub repository, and with the personal access token created in the previous step. Replace myGitUser with your GitHub user name, myGitRepo with your repository name, and accessToken you had saved from the GitHub page:

```
wsk -i package bind /whisk.system/github myGit \
  --param username myGitUser \
  --param repository myGitRepo \
  --param accessToken aaaaa1111a1a1a1a1a111111aaaaaa1111aa1a1a
```

Create a trigger for the GitHub push event type by using your myGit/webhook feed:

```
wsk -i trigger create myGitTrigger --feed myGit/webhook --param events push
```

## Update webhook (on GitHub)

The previous step has created a webhook on GitHub, but you need to edit it as follows before it works:

* Using your browser, go back to GitHub's page for the repository
* Click on the Settings tab
* Select Webhooks on the left pane
* Click the Edit button
* In the Payload URL box, you should see a URL with the format: undefined@10.1.1.xxx
* Replace this segment of the URL with a string of the format authkey:secret@DNSName - you can find authkey:secret from your ~/.wskprops file in flare-frontend, and DNSName with the name associate with PubIP (same you used for letsencrypt)
* The Payload URL should look like: https://d4******-****-****-****-**********80:fr***********************************************************qhQ@js-XXX-YYY-ZZZ-WWW.jetstream-cloud.org/api/v1/namespaces/_/triggers/myGitTrigger

## Test webhook

On flare-frontend, use these commands to create an action and poll activations:

```
wsk -i rule create myRule myGitTrigger /whisk.system/samples/greeting
wsk -i activation poll
```

In GitHub, commit a new file to the repository, and check that the event appears on the activation poll

## Deleting 

If you want to delete what you created for testing above:

```
wsk -i package delete myGit
wsk -i trigger delete myGitTrigger
```

# Add invoker nodes

TBD

# Miscellaneous notes, to-dos

## When ./gradlew distDocker failed

When it failed with the following message, the issue was a missing file in 

```
Step 19/20 : COPY openwhisk-server-key.pem /cert-gen
COPY failed: stat /var/lib/docker/tmp/docker-builder297477457/openwhisk-server-key.pem: no such file or directory
```

This is due to how we're setting up the letsencrypt cert, and file names.

In principle, I'd expect OW to instead look for privkey.pem for this file from:

```
/home/ubuntu/openwhisk/ansible/group_vars/all

    cert: "{{ nginx_ssl_server_cert | default('fullchain.pem') }}"
    key: "{{ nginx_ssl_server_key | default('privkey.pem') }}"
#    cert: "{{ nginx_ssl_server_cert | default('openwhisk-server-cert.pem') }}"
#    key: "{{ nginx_ssl_server_key | default('openwhisk-server-key.pem') }}"
```

But it didn't seem to? 

Perhaps better to just:

```
cd /openwhisk/ansible/roles/nginx/files
cp fullchain.pem openwhisk-server-cert.pem
cp privkey.pem openwhisk-server-key.pem
```

## Using step tool for certs

Using the [step](https://smallstep.com/docs/step-cli/basic-crypto-operations#get-a-tls-certificate-from-lets-encrypt) CLI tool seems like a much cleaner way to get a certificate from letsencrypt. 

Should try bringing nginx down, run step, copy certs to the right place, restart





