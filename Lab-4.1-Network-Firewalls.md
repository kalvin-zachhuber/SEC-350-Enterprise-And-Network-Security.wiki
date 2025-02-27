Kalvin Zachhuber
Professor Ali
SEC-350
2-27-2025

First we need to link the firewall zones to interface, as well as create the firewalls for the DMZ-to-WAN and WAN-to-DMZ, and make them drop connections or attempts by default. Finally, we will make them log any violations of these firewall rules and assign these firewalls to their respective zones. THe commands to do so are as follows:

FOR CREATING AND LINKING ZONES TO INTERFACES

configure
**set zone-policy zone WAN interface eth0**
**set zone-policy zone DMZ interface eth1**
**set zone-policy zone LAN interface eth2**

CREATING DEFAULT DROP ACTION AND ENABLING LOGGING

**set firewall name WAN-to-DMZ default-action drop**
**set firewall name DMZ-to-WAN default-action drop**
**set firewall name WAN-to-DMZ enable-default-log**
**set firewall name DMZ-to-WAN enable-default-log**

ASSIGNING FIREWALLS TO ZONES

**set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN**
**set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ**
**commit **
**save**

Next in order to allow our HTTP traffic from our WAN into the DMZ based web server, we do the following:

**set firewall name WAN-to-DMZ rule 10**
**set firewall name WAN-to-DMZ rule 10 action accept**
**set firewall name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"**
**set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3**
**set firewall name WAN-to-DMZ rule 10 destination port 80**
**set firewall name WAN-to-DMZ rule 10 protocol tcp**

**commit**
**save**

This allows the connection in, but not back out. In order to allow it back out:

**set firewall name DMZ-to-WAN rule 1 description "allow established connections back out"**
**set firewall name DMZ-to-WAN rule 1 action accept**
**set firewall name DMZ-to-WAN rule 1 state established enable**

commit
save

Next, to allow our wazuh TCP connections through our DMZ-to-LAN firewall, we need to add the following

**set firewall name DMZ-to-LAN rule 10 description "agent to wazuh"**
**set firewall name DMZ-to-LAN rule 10 action accept**
**set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10**
**set firewall name DMZ-to-LAN rule 10 destination port 1514,1515**
**set firewall name DMZ-to-LAN rule 10 protocol tcp**

**set firewall name DMZ-to-LAN rule 1 description "allow connections back out"**
**set firewall name DMZ-to-LAN rule 1 action accept**
**set firewall name DMZ-to-LAN rule 1 state established enable**

**set firewall name LAN-to-DMZ rule 1 description "allow connections back out"**
**set firewall name LAN-to-DMZ rule 1 action accept**
**set firewall name LAN-to-DMZ rule 1 state established enable**

Moving on, we create our default LAN-to-WAN firewall so that our LAN clients are able to create WAN connections

**set firewall name LAN-to-WAN default-action drop**
**set firewall name LAN-to-WAN enable-default-log**
**set zone-policy zone WAN from LAN firewall name LAN-to-WAN**
**set firewall name LAN-to-WAN rule 1 action accept**

Then, we make the WAN-to-LAN firewall so that the connections can connect back

**set firewall name WAN-to-LAN default-action drop**
**set firewall name WAN-to-LAN enable-default-log**
**set zone-policy zone LAN from WAN firewall name WAN-to-LAN**
**set firewall name WAN-to-LAN rule 1 description "allow connections back out"**
**set firewall name WAN-to-LAN rule 1 action accept**
**set firewall name WAN-to-LAN rule 1 state related enable**
**set firewall name WAN-to-LAN rule 1 state established enable**

After, we need to create a LAN-to-DMZ firewall so that port 80 from TCP can connect so that our web server can be accessed from the lan, as well as have MGMT ssh into our DMZ.

First we create our LAN-to-DMZ firewall like so:

**set firewall name LAN-to-DMZ rule 10 description "allow 80/tcp from LAN to web01"**
**set firewall name LAN-to-DMZ rule 10 action accept**
**set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3**
**set firewall name LAN-to-DMZ rule 10 destination port 80**
**set firewall name LAN-to-DMZ rule 10 protocol tcp**

**set firewall name LAN-to-DMZ rule 20 description "allow 22/tcp from mgmt01 to DMZ"**
**set firewall name LAN-to-DMZ rule 20 action accept**
**set firewall name LAN-to-DMZ rule 20 source address 172.16.150.10**
**set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.0/29**
**set firewall name LAN-to-DMZ rule 20 destination port 22**
**set firewall name LAN-to-DMZ rule 20 protocol tcp**

I then create my final zones and firewall changes to configure the mgmt wazuh and ssh services on the fw-mgmt and mgmt subnet like so:

FOR THE ZONES

**set zone-policy zone LAN interface eth0**
**set zone-policy zone MGMT interface eth1**
**set firewall name LAN-to-MGMT default-action drop**
**set firewall name MGMT-to-LAN default-action drop**
**set firewall name LAN-to-MGMT enable-default-log**
**set firewall name MGMT-to-LAN enable-default-log**
**set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN**
**set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT**

FOR THE LAN-to-MGMT

**set firewall name LAN-to-MGMT rule 10 description "agent to wazuh server"**
**set firewall name LAN-to-MGMT rule 10 action accept**
**set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10**
**set firewall name LAN-to-MGMT rule 10 destination port 1514,1515**
**set firewall name LAN-to-MGMT rule 10 protocol TCP**

**set firewall name LAN-to-MGMT rule 20 description "MGMT to WAZUH ports 443 and 22"**
**set firewall name LAN-to-MGMT rule 20 action accept**
**set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.10**
**set firewall name LAN-to-MGMT rule 20 destination port 443,22**
**set firewall name LAN-to-MGMT rule 20 protocol TCP**

**set firewall name LAN-to-MGMT rule 1 description "allow connections back out"**
**set firewall name LAN-to-MGMT rule 1 action accept**

FOR THE MGMT-to-LAN 

**set firewall name MGMT-to-LAN rule 10 description "MGMT to LAN"**
**set firewall name MGMT-to-LAN rule 10 action accept**
**set firewall name MGMT-to-LAN rule 10 destination address 172.16.150.0/24**

**set firewall name MGMT-to-LAN rule 20 description "MGMT to DMZ"**
**set firewall name MGMT-to-LAN rule 20 action accept**
**set firewall name MGMT-to-LAN rule 20 destination address 172.16.50.0/29**

**set firewall name MGMT-to-LAN rule 1 description "allow connections back out"**
**set firewall name MGMT-to-LAN rule 1 action accept**
**set firewall name MGMT-to-LAN rule 1 state established enable**
