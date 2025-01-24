Kalvin Zachhuber
Professor Ali
SEC-350
1-23-2025

In this lab, submission and lab document linked below, we used syslog as a service to message between computers as well as an easily accessible log of the network. 

[Lab Document](https://docs.google.com/document/d/1EN2nWxDc6m1-joip1lGaKRCWBIP29txQChin01rqgo0/edit?usp=sharing)

[Submission Document](https://docs.google.com/document/d/1fOzz0_GkBnloUCpeXwPIXVUbhNtD5VFYwp0BSvG_1-A/edit?usp=sharing)


First, to begin the set up of the log service, we added ports 514 UDP and TCP to our firewall using **sudo firewall-cmd --zone=public --add-port=514/TCP(or udp) --permanent**

Next to receive syslog messages over the ports we just added, we edit the **/etc/rsyslog.conf** file on our log01 box. We add the text to the file and restart the service using **sudo vi /etc/rsyslog.conf** and **sudo systemctl restart rsyslog** respectively. 
![image](https://github.com/user-attachments/assets/b9f11eb5-64d7-4def-8746-4bfca1b2a163)


To check to see if rsyslog is listening on those ports use the following command: 
**netstat -tupan | grep 514**

Finally we add a file titled **/etc/rsyslog.d/sec350.conf** on the web01 machine, with the following contents. 

![image](https://github.com/user-attachments/assets/d052b012-a724-4564-93cf-41e92e637cf6)
![image](https://github.com/user-attachments/assets/cff7a306-a4f8-4da8-aafd-79e4327d6eff)

Can then test the log function using the following commands 
On log, run **tail -f /var/log/messages** and on web01 or the other machine with the syslog service, run **logger -t test MESSAGETOSENDTOTHELOGGER**


