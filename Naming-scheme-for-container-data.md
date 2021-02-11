# Introduction

FLARE containers running in OpenWhisk mode use remote storage from a networked server. The idea is to "tar" working directory per lake+container+date into a single file with a well defined name on the server. This way, the server can use scp, and we can move to other storage technologies later (e.g. S3) should we want to.

# Naming scheme

The naming scheme for these archives is as follows:

lakename_date_containername_workingdirectory.tgz

Where:

* lakename is the 4-letter code for a lake (e.g. fcre for Falling Creek Reservoir), and it is passed to the container via the configuration file
* date is today's date, in the format YYYYMMDD, e.g. 20210211 for Feb. 11 2021
* containername is the FLARE container name, e.g. flare-download-noaa
* workingdirectory is a constant name
* tgz is the gziped tar archive

# What goes inside each tgz archive

Each container creates an archive for its own working directory. The working directory has the same name as the container, and is created in the home directory of the contained. For instance, for flare-download-noaa:

```
cd ~
tar -czf fcre_20210211_flare-download-noaa_workingdirectory.tgz flare-download-noaa
```

# Pull/push working directory

## Pull

We need a scheme where a container tries to pull the latest working directories - for itself and any containers it depends on - starting from today and looking backwards day by day until it finds a working directory on the server. 

We can limit this search (e.g. to a single day, yesterday, or to a longer timeframe, e.g. a couple of weeks), as in the following pseudocode:

```
for each containername in (set of dependences) {
  downloaded = False
    for scandate in (today down to N days in the past) {
      if downloaded == False {
        if (scp server:lakename_scandate_containername_workingdirectory.tgz ~) is successful:
          downloaded = True
          cd ~
          tar -xzf lakename_scandate_containername_workingdirectory.tgz
      }
    }
  }
  if downloaded == False {exit container with error}
}
```

## Push

For push, we always upload *only today's date for this container*. For instance, a container such as flare-download-noaa, when it is ready to push, should push only today's data for itself, e.g.:

```
cd ~
tar -czf fcre_20210211_flare-download-noaa_workingdirectory.tgz flare-download-noaa
scp fcre_20210211_flare-download-noaa_workingdirectory.tgz server:fcre_20210211_flare-download-noaa_workingdirectory.tgz
```

## Removing old working directories

We can create a garbage collector container that is invoked daily and removes old data from the server. This will be a little tricky with scp, as there's no delete operation, but we can cross that bridge later.


# Dependences and what goes into the working directory of each container

## flare-download-noaa

### Dependences to pull from:

This container should only pull working directory from:

* flare-download-noaa

### Working directory contents:

The working directory (inside flare-download-data) should have the following data for *only today and the past 4 days*:

* raw data downloaded from NOAA by the QueueDownloader
* NOAAGEFS_1hr data
* NOAAGEFS_6hr data

Important: Data older than 4 days should be removed before pushing, so that old data does not accumulate in the working directory


## flare-download-data

### Dependences to pull from:

This container should only pull the working directory from: 

* flare-download-data

### Working directory contents:

The working directory has the data in git repos from the sensors; git manages updates here, so we don't need to delete anything



## flare-process-observations

### Dependences to pull from:

This container should pull working directories from: 

* flare-process-observations
* flare-download-data

### Working directory contents:

No need to delete anything for now; we may want to fine-tune later



## flare-generate-forecast

### Dependences to pull from:

This container should pull working directories from:

* flare-generate-forecast
* flare-download-noaa
* flare-process-observations

### Working directory contents:

No need to delete anything for now; we may want to fine-tune later



## flare-visualize

### Dependences to pull from:

This container should pull working directory from: 

* flare-generate-forecast
* flare-visualize

### Working directory contents:

No need to delete anything for now; we may want to fine-tune later
