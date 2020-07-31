## Check Network Interfaces

```
ip a
```

## Check Internet Connectivity

```
ping 8.8.8.8
```

## Check Internet Connectivity Using a Specific Network Interface

```
ping -I <interface_name> 8.8.8.8
```

For instance:
```
ping -I enx0015ff025968 8.8.8.8
```

## Check IPOP VPN Connectivity

```
ping 192.168.10.1
```

## Check Uptime

```
uptime
```