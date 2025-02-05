Kalvin Zachhuber
Professor Ali
SEC-250
2-2-2025

In this lab we improved the organization of our syslogs from the different machines on our network.

[Link](https://docs.google.com/document/d/1lh6QQBwv7PWB6Bckm7_zYj_uC5dGUzuiO8_SVlTMb-Y/edit?tab=t.0#heading=h.m2e00bl7jalk) to my lab document

[Link](https://docs.google.com/document/d/1bkS2bwON0RUSycVBtdrRf0oVbVxyYaSAr2SLenItJWc/edit?tab=t.0) to my submission document

To change a password on vyos use the following commands

**configure**

**set system login user {username} authentication plaintext-password {password}**

**commit**

**save**

To configure the syslog service to save authpriv messages from linux systems you need to edit the /etc/rsyslog.conf file on the linux system, enter the file and add a rule stating that the authpriv files will be stored within the log service, looking somthing like 

![image](https://github.com/user-attachments/assets/3db59122-f10d-4fba-9be7-ea71ce8b6eb7)

To forward authentication events from vyos to a remote syslog server, run the following with the IP address being that of the log server.  

![image](https://github.com/user-attachments/assets/d1e3dd49-2dd6-416f-b2d0-f02d4fa03eae)

To create a custom drop in file within the log in order to segregate the different remote logs, follow step II of the lab document or: 

First edit the /etc/rsyslog.conf file on the log server, and recomment the following lines: 

![image](https://github.com/user-attachments/assets/3ca49bfe-7e0d-4597-9413-7cc804f85cbe)


Next, use the following commands to access a file to format the drop in file: 

![image](https://github.com/user-attachments/assets/216e0909-b518-451a-8a97-b53ea3f6b1ca)

We then restart the rsyslog service and can see the drop in file created for the different remote machines logs. 

