## Documentation for flare-download-noaa container

### Overview of container functionality
This container is responsible for downloading meteorological data from NOAA, on a daily basis, for one or more geo-coordinates.

### Key software dependencies
* R
* rNOMADS

### Trigger
This container is triggered on a daily timer 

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
flare-download-noaa-dev:
  site:
    name: fcre
    latitude: 37.27
    longitude: 79.9
    output:
      git:
        remote:
        - server: github.com
          repository: FLARE-forecast/test-data
          branch: flare-download-noaa
## Parameters to Be Set in R
# parameters:
#   group1:
#     parameter1: value1
#     parameter2: value2
#   group2:
#     parameter3: value3
```

### How to Run

Run the following steps in a terminal:

**Step 1:** Run the `flare-install.sh` script to copy the required files into `/opt/flare` directory:

```bash
wget -O - https://raw.githubusercontent.com/FLARE-forecast/FLARE-containers/flare-download-noaa/flare-install.sh | /bin/bash
```

**Step 2:** Change the flare-config.yml file and update your GitHub user-name and user-email and any other settings you want:

```bash
vi /opt/flare/shared/flare-download-noaa/flare-config.yml
```

**Step 3:** Run the `flare-host.sh` script:

```bash
/opt/flare/flare-download-noaa/flare-host.sh
```

It runs the container and the container runs the `flare-container.sh` script which invokes another R script to get the NOAA forecast data for the given point in the config file and pushes them to the corresponding repo/branch/directory on the remote server specified in the config file.

Now, check with your web browser if you can see the new commit you just made in the repo:

https://github.com/FLARE-forecast/test-data/tree/flare-download-noaa

### Source Code

https://github.com/FLARE-forecast/FLARE-containers/tree/flare-download-noaa

### Docker Hub Page

https://hub.docker.com/r/flareforecast/flare-download-noaa