**NOTE:** For running the commands, set `FLARE_CONTAINER_NAME` environment variable to the container name you are willing to run:
- flare-download-noaa (In Progress, Not Functional Yet)
- flare-process-noaa
- flare-download-observations
- flare-process-observations
- flare-generate-forecasts
- flare-visualize

For instance:

```bash
$ export FLARE_CONTAINER_NAME=flare-download-noaa
```

Make sure the environment variable has been set properly by printing that in the terminal

```bash
$ echo $FLARE_CONTAINER_NAME
```

The output should be the name of the variable you have already set:

```bash
flare-download-noaa
```


# Prerequisite

Make sure you can [access GitHub with SSH](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh).


# Build Container

```bash
$ git clone git://github.com/FLARE-forecast/FLARE-containers
$ cd FLARE-containers/$FLARE_CONTAINER_NAME
$ docker build -t flareforecast/$FLARE_CONTAINER_NAME .
```

# flare_lake_examples submodule modification

```bash
03_generate_forecast.R

#!/usr/bin/env Rscript
args = commandArgs(trailingOnly=TRUE)
if (length(args)==0) {
  stop("Container Shared Directory Path is required as an argument.", call.=FALSE)
}

library(dplyr)

#### Move to 03_forecast_inflows.R
config <- yaml::read_yaml(file.path("/root/flare/shared", args[1], "flare-config.yml"))
run_config <- yaml::read_yaml(config$run_config)
forecast_location <- config$forecast_location
execute_location <- config$execute_location

config$run_config <- run_config
config$run_config$forecast_location <- forecast_location
config$run_config$execute_location <- execute_location



04_visualize.R

#!/usr/bin/env Rscript
args = commandArgs(trailingOnly=TRUE)
if (length(args)==0) {
  stop("Container Shared Directory Path is required as an argument.", call.=FALSE)
}

library(tibble)

config <- yaml::read_yaml(file.path("/root/flare/shared", args[1], "flare-config.yml"))
run_config <- yaml::read_yaml(config$run_config)
forecast_location <- config$forecast_location
qaqc_data_location <- config$qaqc_data_location
lake_directory <-file.path("/root/flare", config$lakes_directory, config$lake_name_code)
saved_file <- run_config$restart_file


manager_plot(output_directory = file.path(config$flare_shared_path, config$container$name),
             file_name = saved_file,
             qaqc_location = qaqc_data_location,
             focal_depths = c(1, 5, 8))


manager_plot.R

manager_plot <- function(output_directory,
                         file_name,
                         qaqc_location,
                         focal_depths = c(1, 5, 8)){


  png_file_name <- paste0(output_directory, "/", basename(tools::file_path_sans_ext(file_name)), "_turnover.png")

02_process_observations.R
#!/usr/bin/env Rscript
args = commandArgs(trailingOnly=TRUE)
if (length(args)==0) {
  stop("Container Shared Directory Path is required as an argument.", call.=FALSE)
}

library(dplyr)

config <- yaml::read_yaml(file.path("/root/flare/shared", args[1], "flare-config.yml"))

lake_directory <- file.path(config$flare_path, config$lakes_directory, config$lake_name_code)


NOAA:


#!/usr/bin/env Rscript
args = commandArgs(trailingOnly=TRUE)
if (length(args)==0) {
  stop("Container name is required as an argument.", call.=FALSE)
}

library(dplyr)

#source files and set paths on container
#these directories won't change on container
print(paste("Running NOAA scripts starting at:", as.character(Sys.time())))

#Read configuration file
config_file <- yaml::read_yaml(file.path("/root/flare/shared", args[1], "flare-config.yml"))
output_directory <- file.path(config$flare_shared_path, config$container$name)
```
