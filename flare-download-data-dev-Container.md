## Documentation for flare-download-data-dev container

### Overview of container functionality
This container is responsible for downloading meteorological data from NOAA, on a daily basis, for one or more geo-coordinates.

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
    server: 192.168.20.20
    repository: FLARE-forecast/test-data
    branch: master
    directory: fcre
    pre-run:
      pull: FALSE
    post-run:
      push: FALSE

## Parameters
lake_name_code: fcre
lake_name: Falling Creek Reservoir
noaa_location: flare-download-noaa-dev/test-data/fcre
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
realtime_inflow_data_location:
  git:
    remote:
      server: github.com
      repository: FLARE-forecast/FCRE-data
      branch: fcre-weir-data
      directory:
```

### How to Run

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
/opt/flare/flare-download-data-dev/flare-host.sh flare-download-data-dev
```

It runs the container and the container runs the `flare-container.sh` script which invokes another R script to get the sensor data for the given site.


### Source Code

https://github.com/FLARE-forecast/FLARE-containers/tree/flare-download-data-dev