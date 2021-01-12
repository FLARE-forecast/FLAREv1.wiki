**NOTE:** For running the commands, set `FLARE_CONTAINER_NAME` environment variable to the container name you are willing to run:
- flare-download-noaa
- flare-download-data
- flare-process-observations
- flare-generate-forecasts
- flare-visualize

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
