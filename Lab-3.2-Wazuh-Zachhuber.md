Kalvin Zachhuber
Professor Ali
SEC-350
2-8-2025

In this lab and the previous lab, we installed a wazuh log / monitoring service on our JUMP vm, as well as configured our web01 machine to send its logs through our wazuh service. 

[Link](https://docs.google.com/document/d/1O4w8UUaELxaAsVZG_p4lAGq8ju8O48XVTETnKPBQOWM/edit?usp=sharing) to my lab document 3.1

[Link](https://docs.google.com/document/d/17HmopJhotOh-NV1-GhItDhzhWw33V0WrrJbbwNEXppM/edit?usp=sharing) to my lab document 3.2

[Link](https://docs.google.com/document/d/18qezlCNzE-LOgCZTzJKVNo6XgYaJsJAwmybmE0nIlSw/edit?usp=sharing) to my submission document.


To install the Wazuh server:

![image](https://github.com/user-attachments/assets/aac882a2-8371-47e6-a737-f00a2d9cc32f)

Firewall CMD's:

Refer to the lab documents / CODE section of this GitHub

Installing agent:

![image](https://github.com/user-attachments/assets/93de8bec-f813-45d3-9599-f99e081c3233)

Where agent files are stored / directory structure on web01:

On a Wazuh agent, the agent files are typically stored in the directory "/var/ossec/" on Linux systems, while on Windows systems, they are located in "C:\Program Files (x86)\ossec-agent

