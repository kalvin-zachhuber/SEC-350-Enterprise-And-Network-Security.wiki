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

### Part 2

Next, we need to create a NAT rule that will forward any WireGaurd traffic to our jump machine. The translation address is the IP of our jump box.

**In Vyos config on EDGE**

`set nat destination rule 500 description "Sending WG to Jump on DMZ"`

`set nat destination rule 500 destination port '51820'`

`set nat destination rule 500 inbound-interface 'eth0'`

`set nat destination rule 500 protocol 'udp'`

`set nat destination rule 500 translation address '172.16.50.5'

`set nat destination rule 500 translation port '51820'`

### Part 3 

After doing this, we now need to allow RDP traffic coming from jump on the DMZ, and allow it to then move to MGMT over the LAN. The destination address is the IP of our MGMT FW. TCP port 3389 is the port RDP uses for its connections. 

**In Vyos config on EDGE**

`set firewall name DMZ-to-LAN rule 20 action 'accept'`

`set firewall name DMZ-to-LAN rule 20 description 'Allow RDP traffic from the DMZ to the LAN'`

`set firewall name DMZ-to-LAN rule 20 destination address '172.16.200.11'`

`set firewall name DMZ-to-LAN rule 20 destination port '3389'`

`set firewall name DMZ-to-LAN rule 20 protocol 'tcp'`

`set firewall name DMZ-to-LAN rule 20 source address '172.16.50.5'`

### Part 4 

To finish configuring our firewalls, we lastly need to make a rule that will allow RDP traffic from our jump box via LAN to the MGMT machine. 

**In Vyos config on MGMT**

`set firewall name LAN-to-MGMT rule 20 action 'accept'`

`set firewall name LAN-to-MGMT rule 20 description 'Allow RDP from LAN to MGMT02'`

`set firewall name LAN-to-MGMT rule 20 destination address '172.16.200.11'`

`set firewall name LAN-to-MGMT rule 20 destination port '3389'`

`set firewall name LAN-to-MGMT rule 20 protocol 'tcp'`

`set firewall name LAN-to-MGMT rule 20 source address '172.16.50.5'`

## Configuring our WireGaurd Server

### Part 1

**

We will be configuring our WireGaurd server on our jump machine, as we are using it as our forwarding box. First install 