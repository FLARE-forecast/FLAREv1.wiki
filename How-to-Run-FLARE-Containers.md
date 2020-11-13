**NOTE:** For running the commands, replace `{container-name}` with the actual container name you are willing to run:
- flare-download-noaa
- flare-download-noaa-dev
- flare-download-data
- flare-download-data-dev
- flare-process-observations
- flare-process-observations-dev
- flare-generate-forecasts
- flare-generate-forecasts-dev
- flare-visualize
- flare-visualize-dev

# Prerequisite

Make sure you can [access GitHub with SSH](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh).

# Build Container

```bash
git clone git://github.com/FLARE-forecast/FLARE-containers
cd FLARE-containers
git checkout {container-name}
docker build -t flareforecast/{container-name} .
```

# Install Container on Host

Run the `flare-install.sh` script to copy the required files into `/opt/flare` directory. That needs root access and asks for `sudo` password.

```bash
wget -O - https://raw.githubusercontent.com/FLARE-forecast/FLARE-containers/commons/flare-install.sh | /usr/bin/env bash -s {container-name}
```

# Update Configurations

Change the `flare-config.yml` file and update your GitHub user-name and user-email and any other settings you want:

```bash
vi /opt/flare/shared/{container-name}/flare-config.yml
```

# Run FLARE Host Script

Run the `flare-host.sh` script:

```bash
/opt/flare/{container-name}/flare-host.sh
```

It runs the container and the container runs the `flare-container.sh` script which does the job.


# Run in Debug Mode

To run the scripts in debug mode, just add a `-d` parameter right after the script name. For instance:

```bash
wget -O - https://raw.githubusercontent.com/FLARE-forecast/FLARE-containers/commons/flare-install.sh -d | /usr/bin/env bash -s {container-name}
/opt/flare/{container-name}/flare-host.sh -d

```


# Access Container Bash for Debugging

```bash
docker run -v /opt/flare/shared/:/root/flare/shared/ -it flareforecast/{container-name} /bin/bash
```

Run `flare-container.sh` script in debug mode from the bash inside the container and give `-d` and `{container-name}` as parameters:

```bash
/root/flare/flare-container.sh -d {container-name}
```


# Source Code

https://github.com/FLARE-forecast/FLARE-containers/tree/{container-name}