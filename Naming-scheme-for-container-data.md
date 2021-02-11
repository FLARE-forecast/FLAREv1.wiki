FLARE containers running in OpenWhisk mode use remote storage from a networked server. The naming scheme used to organize this storage is as follows:

[lake_name] / [date] / [container_name] / [working_files]

Where:

* Lake name is the 4-letter code for a lake (e.g. fcre for Falling Creek Reservoir), and it is passed to the container via the configuration file
* Date is today's date, in the format YYYYMMDD, e.g. 20210211 for Feb. 11 2021
* Container name is the FLARE container name, e.g. flare-download-noaa
* Within this directory, we have the container's working files - e.g. files downloaded from NOAA

lakename_date_containername_workingdirectory.tgz

pull working directory:
lakename_today_containername_workingdirectory.tgz
if not, pull:
lakename_yesterday_containername_workingdirectory.tgz

push_working_directory:
lakename_today_containername_workingdirectory.tgz

A container can use the [date] to 