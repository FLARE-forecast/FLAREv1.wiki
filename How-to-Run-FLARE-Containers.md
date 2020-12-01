**NOTE:** For running the commands, set `FLARE_CONTAINER_NAME` environment variable to the container name you are willing to run:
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

For instance:

```bash
export FLARE_CONTAINER_NAME=flare-download-noaa
```

Make sure the environment variable has been set properly by printing that in the terminal

```bash
echo $FLARE_CONTAINER_NAME
```

The output should be the name of the variable you have already set:

```bash
flare-download-noaa
```


# Prerequisite

Make sure you can [access GitHub with SSH](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh).


# Build Container

```bash
git clone git://github.com/FLARE-forecast/FLARE-containers
cd FLARE-containers
git checkout $FLARE_CONTAINER_NAME
docker build -t flareforecast/$FLARE_CONTAINER_NAME .
```


# Install Container on Host

Run the `flare-install.sh` script to copy the required files into `/opt/flare` directory. That needs root access and asks for `sudo` password.

```bash
wget -O - https://raw.githubusercontent.com/FLARE-forecast/FLARE-containers/commons/flare-install.sh | /usr/bin/env bash -s $FLARE_CONTAINER_NAME
```


# Update Configurations

Change the `flare-config.yml` file and update your GitHub user-name and user-email and any other settings you want:

```bash
vi /opt/flare/shared/$FLARE_CONTAINER_NAME/flare-config.yml
```


# Run FLARE Host Script

Run the `flare-host.sh` script:

```bash
/opt/flare/$FLARE_CONTAINER_NAME/flare-host.sh
```

It runs the container and the container runs the `flare-container.sh` script which does the job.


# Run in Debug Mode

To run the scripts in debug mode, just add a `-d` parameter right after the script name. For instance:

```bash
wget -O - https://raw.githubusercontent.com/FLARE-forecast/FLARE-containers/commons/flare-install.sh -d | /usr/bin/env bash -s $FLARE_CONTAINER_NAME
/opt/flare/$FLARE_CONTAINER_NAME/flare-host.sh -d

```


# Access Container Bash for Debugging

```
docker run -v /opt/flare/shared/:/root/flare/shared/ -it flareforecast/$FLARE_CONTAINER_NAME /bin/bash
```

Run `flare-container.sh` script in debug mode from the bash inside the container and give `-d` and `$FLARE_CONTAINER_NAME` as parameters. You need to set the environment variable `FLARE_CONTAINER_NAME` inside the container, again. For instance:

First:

```bash
export FLARE_CONTAINER_NAME=flare-download-noaa
```

Then:

```bash
/root/flare/flare-container.sh -d $FLARE_CONTAINER_NAME
```


# Source Code

https://github.com/FLARE-forecast/FLARE-containers/tree/$FLARE_CONTAINER_NAME


# Cleanup

When you are done, unset the `FLARE_CONTAINER_NAME` environment variable:

```bash
unset FLARE_CONTAINER_NAME
```