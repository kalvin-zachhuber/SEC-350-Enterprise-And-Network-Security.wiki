Kalvin Zachhuber
Professor Ali
SEC-350
2-2-2025

In this lab we changed all of our systems default log settings in order to report detailed data including timezone / offset information. Below are linked the lab and submission document. 

[Lab Document](https://docs.google.com/document/d/1d4OlU7H1ROy1ggXJyPTM34Z1tNT04KxOwFqE1_YQkyo/edit?usp=sharing)
[Submission Document](https://docs.google.com/document/d/1GKT_VgJn5DbKRZJRq6AswdRE4Ds3ajt-gd7STjB0E_4/edit?usp=sharing)


To enhance the details given in a log across different OS systems the commands necessary are: 

**sudo vi /etc/rsyslog.conf** to access and modify the log configuration file

**sudo systemctl restart rsyslog** to enforce the changes we will make seen below 

When accessing the rsyslog.conf file, you need to comment out a specific line, which will look different across different OS's, as seen below. The correct line is typically found beneath the GLOBAL DIRECTIVES tag. 

**CENTOS**
![image](https://github.com/user-attachments/assets/49e35fb5-ec74-4e4d-ba7f-da658524748e)

**UBUNTU**
![image](https://github.com/user-attachments/assets/df403e5f-58e3-4a49-9513-b1e3ce2fa2f3)





