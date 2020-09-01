## Verizon Global Modem USB730L

[Verizon Global Modem USB730L - Linux Integration Guide](https://www.verizonwireless.com/dam/support/pdf/verizon-usb730l-integration-guide.pdf)

[Verizon Global Modem USB730L - View Software Version](https://www.verizon.com/support/knowledge-base-211908/)

[Verizon Global Modem USB730L - Software Update](https://www.verizon.com/support/verizon-global-usb-modem-usb730l-update/)

[Verizon Global Modem USB730L - Install Device Software Update](https://www.verizon.com/support/knowledge-base-211897/)

[Verizon Global Modem USB730L - Sign in to the Admin Page](https://www.verizon.com/support/knowledge-base-211887/)

## Verizon Jetpack MiFi 8800L

[Verizon Jetpack® MiFi® 8800L - User Guide](https://ss7.vzw.com/is/content/VerizonWireless/Devices/Verizon/Jetpack%20MiFi%208800L/User%20Manual/verizon-jetpack-mifi-8800l-um.pdf)

[Verizon Jetpack® MiFi® 8800L - View Software Version](https://www.verizon.com/support/knowledge-base-220939/)

[Verizon Jetpack® MiFi® 8800L - Software Update](https://www.verizon.com/support/verizon-jetpack-mifi-8800l-update/)

[Verizon Jetpack® MiFi® 8800L - Update Firmware](https://www.verizon.com/support/knowledge-base-220985/)

[Verizon Jetpack® MiFi® 8800L - Restore Settings to Factory Defaults](https://www.verizon.com/support/knowledge-base-220943/)

## Check the Health Status of the System

### Check if the USB modem ("Novatel Wireless") has been recognized

```
$ lsusb
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 003: ID 8087:0a2b Intel Corp. 
Bus 001 Device 002: ID 04b4:6570 Cypress Semiconductor Corp. 
Bus 001 Device 004: ID 1410:9031 Novatel Wireless 
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

The device number for "Novatel Wireless" should be a small number (`004` here) and stay unchanged unless we reset the modem. If it keeps changing to larger numbers, it means the device is registering and unregistering frequently and that's a sign of connection instability.

### Check the device derivers messages

```
$ dmesg
...
[    9.495311] cdc_ether 1-4:1.0 enx0015ff080733: renamed from eth0
...
```

### Check if the modem network interface (`enx0015ff030033` here) is loaded and have an IP address assigned to (`100.97.156.57` here)

```
$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: enp2s0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
    link/ether 00:01:c0:20:56:c6 brd ff:ff:ff:ff:ff:ff
3: eno1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:01:c0:20:56:cc brd ff:ff:ff:ff:ff:ff
    inet 128.173.186.22/22 brd 128.173.187.255 scope global eno1
       valid_lft forever preferred_lft forever
    inet6 2001:468:c80:610b:201:c0ff:fe20:56cc/64 scope global dynamic mngtmpaddr 
       valid_lft 2591938sec preferred_lft 604738sec
    inet6 fe80::201:c0ff:fe20:56cc/64 scope link 
       valid_lft forever preferred_lft forever
4: wlp1s0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
    link/ether 60:f6:77:df:23:07 brd ff:ff:ff:ff:ff:ff
5: ipop: <BROADCAST,MULTICAST,NOARP,UP,LOWER_UP> mtu 1280 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether 62:d8:98:1b:f0:60 brd ff:ff:ff:ff:ff:ff
    inet 192.168.10.12/16 brd 192.168.255.255 scope global ipop
       valid_lft forever preferred_lft forever
    inet6 fd50:dbc:41f2:4a3c:b7e5:e403:6281:f1fd/64 scope global 
       valid_lft forever preferred_lft forever
    inet6 fe80::60d8:98ff:fe1b:f060/64 scope link 
       valid_lft forever preferred_lft forever
25: enx0015ff030033: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 00:15:ff:03:00:33 brd ff:ff:ff:ff:ff:ff
    inet 100.97.156.57/30 brd 100.97.156.59 scope global dynamic enx0015ff030033
       valid_lft 1289sec preferred_lft 1289sec
    inet6 2600:1003:b858:21fa:215:ffff:fe03:33/64 scope global dynamic mngtmpaddr noprefixroute 
       valid_lft 86395sec preferred_lft 14395sec
    inet6 fe80::215:ffff:fe03:33/64 scope link 
       valid_lft forever preferred_lft forever
```

If the cellular network interface gets an IP, it means the connection is established, even if internet activities are quite limited because of bad reception.

### Check if you can `ping` Google

```
~$ ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=55 time=7.01 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=55 time=7.02 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=55 time=7.00 ms
```

## Check Internet Connectivity Using a Specific Network Interface

```
$ ping -I <interface_name> 8.8.8.8
```

For instance:
```
$ ping -I enx0015ff025968 8.8.8.8
```

## Check IPOP VPN Connectivity

```
$ ping 192.168.10.2
```

## Check Signal Strength

### Using Modem Admin Interface

On a web browser window, go to http://my.usb or http://192.168.1.1. Make sure you are not connected to any other internet connections such as WiFi or Ethernet.

### Using Your Cellphone

[How to measure signal strength in Decibels on your cell phone?](https://www.signalbooster.com/blogs/news/how-to-measure-signal-strength-in-decibels-on-your-cell-phone)

![3g_vs_4g_lte_signal_strength_in_dbm](https://cdn.shopify.com/s/files/1/1142/1404/articles/3g_vs_4g_lte_signal_strength_in_dbm.png)

## Check System Uptime

```
uptime
```

## Bios Settings

Press the DEL or Esc key during the boot until the BIOS Setup appears.

## Boot Menu

Press the F7 key during the boot until the Boot Menu appears.

## Best Practices

- The USB730L modems should work out of the box without absolutely any configuration change. Trying to configure them may result in unstable connections.
- The USB730L modems won't work if the computer is connected to another network, WiFi or Ethernet, using an IP address in the range of 192.168.1.xxx.
- The gateway may not recognize the SD card after insertion. In that case, removing and reinserting that should fix the issue.