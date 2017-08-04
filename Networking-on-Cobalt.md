coming soon

## Troubleshooting

### The message "mTCP: IPADDR must be set" shows up when I run FTPSRV
This means the DHCP program did not automatically obtain an IP address for some reason. Try running this command:
```
\SYSTEM\BIN\DHCP
```
After the program is finished, try running FTPSRV again. If it still doesn't work, you'll have to manually set an IP address in the `MTCPCFG.TXT` file. You can do that by typing in this command:
```
edit \SYSTEM\NET\MTCPCFG.TXT
```
Then scroll down until you see `#ftpsrv_ext_ipaddr`. Delete the pound sign (#) from the start of the line, and replace `some.ip.addr.here` with a valid IP address for your network.