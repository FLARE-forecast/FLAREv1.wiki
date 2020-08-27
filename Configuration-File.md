The configuration file for FLARE containers uses the YAML format. Multiple containers that run on the same host are configured with the same YAML file; each container's configuration is preceded by the container's name, as in the example below.

**Note: this is an example of the structure of the YAML file that may not reflect the latest configuration of a particular container. Please refer to each container's documentation in the FLARE wiki for the most up-to-date configuration information**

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

flare-logger-interface-campbell:
  datalogger:
    port                  : tty1
    baud-rate             : 9600
  git:
    local:
      server              : 127.0.0.1
      repository          : CareyLabVT/SCCData.git
      branch              : master
      user                : vahid-dan

flare-download-noaa:
  noaa:
    server                : noaa.com
    coordinate:
      - [29.6516, -82.3248]
      - [37.2296, -80.4139]
      - [43.0731, -89.4012]

flare-git-server:
  git:
    local:
      network:
        forwarded-ports   :                 # if the list is not empty, container forwarded from host
          - 22
          - 80
          - 443
        ip-address        : 172.16.1.10     # the address server will listen to; could be host (if forwarded)
        hostname          : hostname.domain
      repository          : root/FLAREdata.git
      branch              : master
      user:
        name              : Administrator         # this is the default from gitlab
        email             : admin@hostname.domain
        password:         # if it's required, we can configure by computing hash of a private key
          hash-method     : md5 
          hash-source     : /root/.ssh/id_rsa
        public-ssh-key    : /root/.ssh/id_rsa.pub
      mounted-volumes:
        data              : /root/gitlab/data   # mounts into /var/opt/gitlab
        config            : /root/gitlab/config # mounts into /etc/gitlab
        logs              : /root/gitlab/logs   # mounts into /var/logs/gitlab

flare-git-push:
  git:
    local:
      server              : 127.0.0.1
      repository          : CareyLabVT/SCCData.git
      branch              : master
      user                : vahid-dan
    remote:
      server              : github.com
      repository          : CareyLabVT/SCCData.git
      branch              : master
      user                : vahid-dan
      private-ssh-key     : /home/vd/.ssh/id_rsa

flare-visualization-pdfplots:
  git:
    local:
      server              : 127.0.0.1
      repository          : CareyLabVT/SCCData.git
      branch              : master
      user                : vahid-dan
      file:
        - input.csv
        - status.csv
    remote:
      server              : github.com
      repository          : CareyLabVT/SCCData.git
      branch              : master
      user                : vahid-dan
      private-ssh-key     : /home/vd/.ssh/id_rsa

flare-model-run-enkf-glm:
  git:
    local:
      server              : 127.0.0.1
      repository          : CareyLabVT/SCCData.git
      branch              : master
      user                : vahid-dan
    workspace:
      server              : 127.0.0.1
      repository          : CareyLabVT/SCCData.git
      branch              : workspace
      user                : vahid-dan
    remote:
      server              : github.com
      repository          : CareyLabVT/SCCData.git
      branch              : master
      user                : vahid-dan
      private-ssh-key     : /home/vd/.ssh/id_rsa  
```