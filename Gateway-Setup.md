## Ubuntu Installation on SD Card

## Upgrade Ubuntu

```
sudo apt update -y
sudo apt upgrade -y
sudo apt autoremove -y
```

## Install Vim

```
sudo apt install vim -y
```

## Change Hostname

Edit the hostname in the following files:

```
sudo vi /etc/hostname
sudo vi /etc/hosts
```

Change the hostname before a reboot:

```
sudo hostname <new_hostname>
```