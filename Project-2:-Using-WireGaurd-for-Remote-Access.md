Cameron Jalbert, Kalvin Zachhuber, Micheal Mansfield

Professor Syed

SEC-350

# Using a Split Tunnel and WireGaurd for Remote Access

***
In this project, we reconfigure our MGMT and Edge firewalls as well as our jump system in order to be able to remotely access our FW, using RDP. 

## Initial Firewall Configuration 

### Part 1

Our goal here is to create a new rule to allow traffic from our WireGaurd service to go from the WAN to our jump box on the DMZ. UDP port 51820 is the port WireGaurd uses for its connections. 

**In Vyos config on EDGE**

`set firewall name WAN-to-DMZ rule 500 action accept`

`set firewall name WAN-to-DMZ rule 500 description "Allows WG from WAN to JUMP on DMZ"`

`set firewall name WAN-to-DMZ rule 500 destination port 51820`

`set firewall name WAN-to-DMZ rule 500 protocol udp`