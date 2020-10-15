The configuration file for FLARE containers uses the YAML format. Multiple containers that run on the same host are configured with the same YAML file; each container's configuration is preceded by the container's name, as in the example below.

**Note: this is an example of the structure of the YAML file that may not reflect the latest configuration of a particular container. Please refer to each container's documentation in the FLARE wiki for the most up-to-date configuration information**

```yaml
### Configuration File for CIBR-FLARE Project
## General Settings
git:
  remote:
    server: github.com
    branch: master
    ssh-key-private:
    user-name:
    user-email:
## Container Settings
container:
  name: flare-generate-forecast-dev
  working-directory:
    pre-run-pull: FALSE
    post-run-push: FALSE
    git:
      remote:
        server: 192.168.20.20
        port:
        repository: FLARE-forecast/test-data
        branch: master
        directory: fcre

##########################
# Lake information
###########################

lake_name_code: fcre
lake_name: Falling Creek Reservoir
lake_latitude: 37.307   #Degrees North
lake_longitude: 79.837  #Degrees West
local_tzone: "EST"
```