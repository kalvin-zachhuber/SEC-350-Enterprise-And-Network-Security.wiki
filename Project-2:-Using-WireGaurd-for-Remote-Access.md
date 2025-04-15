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
```
set firewall name WAN-to-DMZ rule 500 action accept
set firewall name WAN-to-DMZ rule 500 description "Allows WG from WAN to JUMP on DMZ"
set firewall name WAN-to-DMZ rule 500 destination port 51820
set firewall name WAN-to-DMZ rule 500 protocol udp
```
### Part 2

Next, we need to create a NAT rule that will forward any WireGaurd traffic to our jump machine. The translation address is the IP of our jump box.

**In Vyos config on EDGE**
```
set nat destination rule 500 description "Sending WG to Jump on DMZ"
set nat destination rule 500 destination port '51820'`
set nat destination rule 500 inbound-interface 'eth0'
set nat destination rule 500 protocol 'udp'
set nat destination rule 500 translation address '172.16.50.5'
set nat destination rule 500 translation port '51820'
```
### Part 3 

After doing this, we now need to allow RDP traffic coming from jump on the DMZ, and allow it to then move to MGMT over the LAN. The destination address is the IP of our MGMT FW. TCP port 3389 is the port RDP uses for its connections. 

**In Vyos config on EDGE**
```
set firewall name DMZ-to-LAN rule 20 action 'accept'
set firewall name DMZ-to-LAN rule 20 description 'Allow RDP traffic from the DMZ to the LAN'
set firewall name DMZ-to-LAN rule 20 destination address '172.16.200.11'
set firewall name DMZ-to-LAN rule 20 destination port '3389'
set firewall name DMZ-to-LAN rule 20 protocol 'tcp'
set firewall name DMZ-to-LAN rule 20 source address '172.16.50.5'
```
### Part 4 

To finish configuring our firewalls, we lastly need to make a rule that will allow RDP traffic from our jump box via LAN to the MGMT machine. 

**In Vyos config on MGMT**
```
set firewall name LAN-to-MGMT rule 20 action 'accept'
set firewall name LAN-to-MGMT rule 20 description 'Allow RDP from LAN to MGMT02'
set firewall name LAN-to-MGMT rule 20 destination address '172.16.200.11'
set firewall name LAN-to-MGMT rule 20 destination port '3389'
set firewall name LAN-to-MGMT rule 20 protocol 'tcp'
set firewall name LAN-to-MGMT rule 20 source address '172.16.50.5'
```
## Configuring our WireGaurd Server

### Part 1

**On the Jump Machine**

We will be configuring our WireGaurd server on our jump machine, as we are using it as our forwarding box. First install WireGaurd with:

```
sudo apt update
sudo apt install wiregaurd-y
```

### Part 2 

Next, we will create the key pairs needed for remote access, as well as enable IP forwarding.

```
sudo -i
cd /etc/wiregaurd/
umask 077; wg genkey | tee privatekey | wg pubkey > publickey
sysctl -w net.ipv4.ip_forward=1
```

We will then send this key to our client machine, we used SCP.

### Part 3 

Next, we will modify the default WireGaurd configuration file to have the following:

```nano wg0.conf```

```
[Interface]
Address = 10.124.200.2/32
ListenPort = 51820
PrivateKey = <PASTE SERVER PRIVATE KEY FROM LAST STEP>
SaveConfig = true
PreUp = iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE
PostDown = iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE

[Peer]
PublicKey = <PASTE CLIENT PUB KEY LATER>
AllowedIPs = 10.124.200.100/32
Endpoint = 10.0.17.18:51820
```
The endpoint IP here is the IP of our Traveler machine. 

### Part 4 

Now, we will configure our client, or traveler in this case. 

**On traveler**

Navigate to wiregaurd.com/install, and choose the correct OS

### Part 5

After installing wiregaurd, in the GUI, click the dropdown arrow next to "Add Tunnel", and choose "Add Empty Tunnel". This will create our keypair. Copy the public key and save it somewhere relevant, and then send the key to the jump box as it needs to enter the wg0.conf file from earlier. 

Once the key is on the jump machine, enter the following in the wg0.conf file:

```
[Interface]
PrivateKey = <CLIENT PRIVATE KEY, GENERATED AUTOMATICALLY>
ListenPort = 51820
Address = 10.124.200.100/24

[Peer]
PublicKey = <PASTE SERVER PUB KEY>
AllowedIPs = 10.124.200.2/32, 172.16.200.11/32
Endpoint = 10.0.17.118:51820
PersistentKeepalive = 60
```

### Part 6

Now that we have finished modifying the wg0.conf file, we can start our server with:

``` systemctl enable --now wg1quick@wg0 ```

### Part 7 

Finally, we will test the WG connection on traveler by clicking "activate" on the tunnel we created, you will then see data being sent and received in the GUI. Finally, open RDP and connect to **172.16.200.11**

# Sources 

***

https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-20-04

https://www.wireguard.com/install/

https://www.cyberciti.biz/faq/ubuntu-20-04-set-up-wireguard-vpn-server/#WireGuard_server_firewall_config 