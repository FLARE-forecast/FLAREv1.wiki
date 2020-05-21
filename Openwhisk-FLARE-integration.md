# Evolving guidelines for how to integrate FLARE with Openwhisk

## Container image

It seems important that our FLARE container images are able to run in two modes of operation:

### Manual mode (no Openwhisk integration)

Here, a user would run the container from the command-line of a host. This would be helpful for development, debugging, and to run FLARE (or individual FLARE modules) not in an "online forecast" mode. 

In this mode, I think we can safely assume that there is only one FLARE instance/lake in use in the host, that all containers run on the same host (e.g. an user's desktop), and that host volumes can be mounted in the container. The event/action here is essentially equivalent to a user manually running the container. Configuration can be passed to the container by docker run.

(This is essentially the mode Vahid has been developing containers as of May 2020)

### Openwhisk mode

Here, containers are started/destroyed by the Openwhisk invoker, and actions run inside of them. The container is strictly stateless - there is no option to mount volumes - and an Openwhisk cluster should be able to handle multiple FLARE instances for multiple lakes.

In this mode, the container image needs to have a Web service endpoint (e.g. FLASK) compliant with the Openwhisk REST API (/init, /run) to invoke actions. Since there is no mounted volume, the configuration is passed through the Openwhisk API (dictionary).

While in manual mode we can use a mounted volume for performance enhancements (e.g. local files that were downloaded from git repositories pulled in previous invocations), in Openwhisk mode we'll need to figure out a different mechanism. We can use gitlab containers running locally in the same LAN as the Openwhisk cluster to store this state. 

### Container image design

It should be possible to have a single image that can be used to run in both modes:

* In manual mode, the REST API is basically unused, and the container runs the FLARE code upon container startup, configured from docker run CLI and gets configuration and mounted volumes also from CLI. 

* In Openwhisk mode, the container does not run FLARE code upon container startup - FLARE code is invoked through the API stub upon receiving the /init REST call from Openwhisk. This may involve some pre-FLARE-execution steps (e.g. download a snapshot of git local files), and post-FLARE-execution steps (e.g. upload new snapshot of git local files)


## Near-term tasks:

### Test manual invocation of a .js action without Openwhisk

#### Task 1: manual invoke, simple Javascript action

Follow the instructions [in this tutorial](https://medium.com/openwhisk/advanced-debugging-of-openwhisk-actions-518414636932) in your own computer. You should be able to start the openwhisk/nodejs6action Dockerhub container, and get to the point where you can init and run an action:

'''
> invoke.py init hello.js 
{"OK":true}

> invoke.py run '{"name":"manual invoke"}'
{"greeting":"Hello manual invoke!"}
'''

#### Task 2: manual invoke, simple Python action

Repeat task 1, but now use a Python action instead of .js, using the openwhisk/python3action Dockerhub container

#### Task 3: Openwhisk invoke, simple Python action

Repeat task 2, but now invoke using Openwhisk on the ACIS cluster, with something along the lines of:

'''
wsk action create <ACTION_NAME> --docker <IMAGE>
'''

#### Task 4: Openwhisk invoke, FLARE container

Start with the flareforecast/flare-external-driver-interface-noaa Dockerhub container.

Then, add Python, FLASK and whatever else is necessary to get the Openwhisk API endpoint up and running on port 8080. 

Invoke the flare-forecast.sh script inside the modified flareforecast/flare-external-driver-interface-noaa container, using an Openwhisk action




