## Documentation for flare-download-noaa-dev container

### Overview of container functionality

This container is responsible for downloading meteorological data from NOAA, on a daily basis, for one or more geo-coordinates.


### Key software dependencies

* System Packages: R
* R Packages: rNOMADS, RCurl, stringr, yaml


### Trigger

This container is triggered on a daily timer.


### Inputs and outputs

**Input:** Name, Latitude, and Longitude of a Site

**Output:** NOAA Forecast for the Site


### Error logs


### Configuration file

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
  name: flare-download-noaa-dev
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
        ssh-key-private:
        user-name:
        user-email:
  site:
    name: fcre
    latitude: 37.27
    longitude: 79.9
```


### How to Run

Build the container:

```bash
git clone git@github.com:FLARE-forecast/FLARE-containers
cd FLARE-containers
git checkout flare-download-noaa-dev
docker build -t flareforecast/flare-download-noaa-dev .
```

Run the following steps in a terminal:

**Step 1:** Run the `flare-install.sh` script to copy the required files into `/opt/flare` directory:

```bash
wget -O - https://raw.githubusercontent.com/FLARE-forecast/FLARE-containers/commons/flare-install.sh | /usr/bin/env bash -s flare-download-noaa-dev
```

**Step 2:** Change the flare-config.yml file and update your GitHub user-name and user-email and any other settings you want:

```bash
vi /opt/flare/shared/flare-download-noaa-dev/flare-config.yml
```

**Step 3:** Run the `flare-host.sh` script:

```bash
/opt/flare/flare-download-noaa-dev/flare-host.sh
```

It runs the container and the container runs the `flare-container.sh` script which invokes another R script to get the NOAA forecast data for the given point in the config file.


### Run in Debug Mode

To run the scripts in debug mode, just add a `-d` parameter right after the script name. For instance:

```bash
wget -O - https://raw.githubusercontent.com/FLARE-forecast/FLARE-containers/commons/flare-install.sh -d | /usr/bin/env bash -s flare-download-noaa-dev
/opt/flare/flare-download-noaa-dev/flare-host.sh -d

```


### Access Container Bash for Debugging

```bash
docker run -v /opt/flare/shared/:/root/flare/shared/ -it flareforecast/flare-download-noaa-dev /bin/bash
```

Run `flare-container.sh` script in debug mode from the bash inside the container:

```bash
/root/flare/flare-container.sh -d flare-download-noaa-dev
```


### Source Code

https://github.com/FLARE-forecast/FLARE-containers/tree/flare-download-noaa-dev


### Docker Hub

Dev containers are not pushed to Docker Hub Container Registry. You need to build them yourself.