## Documentation for FLARE-external-driver-interface-NOAA container

### Overview of container functionality
This container is responsible for downloading meteorological data from NOAA, on a daily basis, for one or more geo-coordinates.

### Key software dependences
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
flare-external-driver-interface-noaa:
  noaa:
    site:
      name                : fcre
      latitude            : 37.27
      longitude           : 79.9
  git:
    ssh-key:
      private             : # /home/$USER/.ssh/id_rsa (default for non-root), /root/.ssh/id_rsa (default for root)
    remote:
      server              : github.com
      repository          : FLARE-forecast/test-data
      branch              : flare-external-driver-interface-noaa
      user:
        name              :
        email             :
```

### How to Run

Run the following steps in a terminal:

**Step 1:** Run the `flare-install.sh` script to copy the required files into `/opt/flare` directory:

```bash
source <(curl -s https://raw.githubusercontent.com/FLARE-forecast/FLARE-containers/flare-external-driver-interface-noaa/flare-install.sh)
```

**Step 2:** Change the flare-config.yml file and update your GitHub user-name and user-email and any other settings you want:

```bash
vi /opt/flare/shared/flare-external-driver-interface-noaa/flare-config.yml
```

**Step 3:** Run the `flare-host.sh` script:

```bash
/opt/flare/flare-external-driver-interface-noaa/flare-host.sh
```

It runs the container and the container runs `flare-container.sh` script which invokes another R script to get the NOAA forecast data for the given point in the config file and pushes them to the corresponding repo/branch/directory on the remote server specified in the config file.

Now, check in your web browser if you can see the new commit you just made in the repo:

https://github.com/FLARE-forecast/test-data/tree/flare-external-driver-interface-noaa

### Source Code

https://github.com/FLARE-forecast/FLARE-containers/tree/flare-external-driver-interface-noaa

### Docker Hub Page

https://hub.docker.com/r/flareforecast/flare-external-driver-interface-noaa