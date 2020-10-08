## Documentation for flare-download-noaa-dev container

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
    output:
      git:
        remote:
          server: github.com
          port:
          repository: FLARE-forecast/test-data
          branch: flare-download-noaa
          directory:
          ssh-key-private:
          user-name:
          user-email:
```

### How to Run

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

It runs the container and the container runs the `flare-container.sh` script which invokes another R script to get the NOAA forecast data for the given point in the config file and pushes them to the corresponding repo/branch/directory on the remote server specified in the config file.

Now, check with your web browser if you can see the new commit you just made in the repo:

https://github.com/FLARE-forecast/test-data/tree/flare-download-noaa

### Run in Debug Mode

To run the scripts in debug mode, just add a `-d` parameter right after the script name. For instance:

```bash
wget -O - https://raw.githubusercontent.com/FLARE-forecast/FLARE-containers/commons/flare-install.sh -d | /usr/bin/env bash -s flare-download-noaa-dev
/opt/flare/flare-download-noaa-dev/flare-host.sh -d

```


### Source Code

https://github.com/FLARE-forecast/FLARE-containers/tree/flare-download-noaa-dev