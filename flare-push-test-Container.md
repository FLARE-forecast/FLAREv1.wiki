# Description

This is a sample container that reads a configuration file and public SSH key from the host and pushes an update to the repository/branch specified in the config file.

# Run `flare-push-test` Container

Run the following steps in a terminal:

**Step 1:** Run the `flare-install.sh` script to copy the required files into `/opt/flare` directory:

```bash
source <(curl -s https://raw.githubusercontent.com/FLARE-forecast/FLARE-containers/flare-push-test/flare-install.sh)
```

**Step 2:** Change the flare-config.yml file and update your GitHub user-name and user-email and any other settings you want:

```bash
vi /opt/flare/shared/flare-config.yml
```

**Step 3:** Run the `flare-host.sh` script:

```bash
/opt/flare/flare-host.sh
```

It runs the container and the container runs `flare-container.sh` script and adds the most current date to `date.log` and commits and pushes the file to the repository/branch specified in the `flare-config.yml` file.


Now, check in your web browser if you can see the new commit you just made in the repo:

https://github.com/FLARE-forecast/FLARE-containers/tree/test1

https://github.com/FLARE-forecast/FLARE-containers/tree/test2

# Source Code

https://github.com/FLARE-forecast/FLARE-containers/tree/flare-push-test

# Test Branches

https://github.com/FLARE-forecast/FLARE-containers/tree/test1

https://github.com/FLARE-forecast/FLARE-containers/tree/test2

# Docker Hub Page

https://hub.docker.com/r/flareforecast/flare-push-test