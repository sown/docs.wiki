We still have one old iDRAC which doesn't support SSH, in `backup-b32-1`. It can be accessed from the GW servers with `ipmitool`, and you can get a serial-over-lan console like:

```
ipmitool -I lan -H backup-b32-1-ipmi -U sown isol activate
```

To powercycle it:

```
ipmitool -I lan -H backup-b32-1-ipmi -U sown power off|on|cycle|reset|diag|soft
```

To get into the BIOS, <Esc><!> is the serial equivalent of <F11> and will get you a boot menu, then select system setup.