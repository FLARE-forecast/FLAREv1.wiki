## Documentation for flare-download-data-dev container

### Overview of container functionality

This container is responsible for downloading sensor data for a specific location required for running the forecasts.


### Key software dependencies


### Trigger

This container is triggered on a daily timer 


### Inputs and outputs

**Input:** Name of a Site, Paths to the Sensor Data of the Site

**Output:** Downloaded Sensor Data of the Site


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
  name: flare-download-data-dev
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
## Parameters
lake_name_code: fcre
lake_name: Falling Creek Reservoir
noaa_location: flare-download-noaa-dev/fcre
realtime_insitu_location:
  git:
    remote:
      server: github.com
      repository: FLARE-forecast/FCRE-data
      branch: fcre-catwalk-data
      directory:
realtime_met_station_location:
  git:
    remote:
      server: github.com
      repository: FLARE-forecast/FCRE-data
      branch: fcre-metstation-data
      directory:
manual_data_location:
  git:
    remote:
      server: github.com
      repository: FLARE-forecast/FCRE-data
      branch: fcre-manual-data
      directory:
  manual-downloads:
  - url: https://portal.edirepository.org/nis/dataviewer?packageid=edi.389.4&entityid=c1db8816742823eba86696b29f106d0f
    file-name: Met_final_2015_2019.csv
realtime_inflow_data_location:
  git:
    remote:
      server: github.com
      repository: FLARE-forecast/FCRE-data
      branch: fcre-weir-data
      directory:
```


### How to Run

Build the container:

```bash
git clone git@github.com:FLARE-forecast/FLARE-containers
cd FLARE-containers
git checkout flare-download-data-dev
docker build -t flareforecast/flare-download-data-dev .
```

Run the following steps in a terminal:

**Step 1:** Run the `flare-install.sh` script to copy the required files into `/opt/flare` directory:

```bash
wget -O - https://raw.githubusercontent.com/FLARE-forecast/FLARE-containers/commons/flare-install.sh | /usr/bin/env bash -s flare-download-data-dev
```

**Step 2:** Change the flare-config.yml file and update your GitHub user-name and user-email and any other settings you want:

```bash
vi /opt/flare/shared/flare-download-data-dev/flare-config.yml
```

**Step 3:** Run the `flare-host.sh` script:

```bash
/opt/flare/flare-download-data-dev/flare-host.sh
```

It runs the container and the container runs the `flare-container.sh` script which does the job in the container.


### Run in Debug Mode

To run the scripts in debug mode, just add a `-d` parameter right after the script name. For instance:

```bash
wget -O - https://raw.githubusercontent.com/FLARE-forecast/FLARE-containers/commons/flare-install.sh -d | /usr/bin/env bash -s flare-download-data-dev
/opt/flare/flare-download-data-dev/flare-host.sh -d

```


### Access Container Bash for Debugging

```bash
docker run -v /opt/flare/shared/:/root/flare/shared/ -it flareforecast/flare-download-data-dev /bin/bash
```

Run `flare-container.sh` script in debug mode from the bash inside the container:

```bash
/root/flare/flare-container.sh -d flare-download-data-dev
```


### Source Code

https://github.com/FLARE-forecast/FLARE-containers/tree/flare-download-data-dev


### Docker Hub

Dev containers are not pushed to Docker Hub Container Registry. You need to build them yourself.