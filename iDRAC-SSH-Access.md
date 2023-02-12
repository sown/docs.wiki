You can log into our iDRACs over SSH, via either of the GW servers.

For example:
```
me@login:~$ sudo ssh -J gw-b32 sown@vms-b32-1-ipmi
```

You can get a serial console with:
```
console com2
```
To exit the serial console, use control + `\`.

And powercycle the machine with:
```
racadm serveraction powercycle
```

See full options with eg:
```
> racadm help serveraction
serveraction -- perform system power management operations

Usage:

racadm serveraction <action>

action    server power management operation to peform

Valid actions:

powerdown       - power server off
powerup         - power server on
powercycle      - perform server power cycle
hardreset       - force hard server power reset
powerstatus     - display current power status of server
```