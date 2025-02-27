Kalvin Zachhuber

To display the configuration commands used on a vyos firewall, use the following:

**show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" >> output.txt**
**less output.txt**