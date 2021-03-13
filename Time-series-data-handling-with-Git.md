# Introduction

FLARE builds upon [Git services to handle time-series data from sensors](Role-of-Git-in-FLARE). This document overviews the workflow for handling time-series data in FLARE using Git.

# Overview and terminology

These are the main users/systems that interact with Git data in FLARE:

* Data logger: responsible for acquiring data from sensors; deployed in the field
* Gateway: responsible for staging data from the logger, and transferring data over the Internet; also deployed in the field/edge
* Git server: responsible for storing data in the cloud, and exposing it via the Git protocol; may be deployed in a public cloud service (e.g. Github), or in a private server (e.g. Gitlab Docker container)
* Git user client: responsible for manually editing data when needed (e.g. gap-filling, manual QA/QC) and issuing pull requests; typically a laptop or desktop computer
* Git management client: responsible for management of Git repository data files (e.g. handling large files/repos); typically a laptop/desktop, or a cloud instance
* Long-term archive: responsible for long-term, persistent storage of processed time-series data with associated meta-data; for example, [EDI](https://environmentaldatainitiative.org/edi/)

These are Git repositories, branches and files associated with Git data in FLARE:

* lake-data-raw: a Git repository storing raw time-series data for a lake
* lake-data-processed: a Git repository storing processed time-series data for a lake
* lake-site-data: a branch of a Git repository storing data for a particular sensor site (e.g. buoy, catwalk, metstation, inflow)
* lake-timeseriesname-raw_id.csv: a file containing raw time series data from a given sensor. The identifier id is a monotonically increasing number
* lake-timeseriesname-processed_id.csv: a file containing processed time series data from a given sensor. The identifier id is a monotonically increasing number

# General workflow




