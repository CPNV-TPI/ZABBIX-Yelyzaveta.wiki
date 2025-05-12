To be able to monitor our server with Zabbix we have to add it to the Hosts on Zabbix Server using web interface.

To do so, first things first we have to go to the Hosts tab and click Create Host on upper right corner.

![Pasted image 20250512104713](https://github.com/user-attachments/assets/8db23912-8ae7-4065-bd11-22d5853acf3a)

Here we have to enter the hostname of the machine we plan to monitor:

![Pasted image 20250512104814](https://github.com/user-attachments/assets/e2c560e0-50fc-4ec1-bec3-03fc5c57a509)

After that we have to pick the Host group:

![Pasted image 20250512104850](https://github.com/user-attachments/assets/c1f13622-d542-4338-94c4-592b21e9aa3c)


Pick the one that fits most the description of your machine: (can be multiple)

![Pasted image 20250512104910](https://github.com/user-attachments/assets/b2c47917-9cbd-434e-a675-196ae2354854)

After that we can pick the desired template to be able to collect the metrics right away, or you can configure the metrics manually later

![Pasted image 20250512104928](https://github.com/user-attachments/assets/e3e61865-1881-4024-92cf-c9eec8f4d896)


For the test purposes I will go with Linux by Zabbix agent

![Pasted image 20250512104954](https://github.com/user-attachments/assets/9baeb12d-79f3-4727-883d-5e8eb90ef62f)

Now we have to configure the interface, by clicking on Add in Interfaces section.

![Pasted image 20250512105022](https://github.com/user-attachments/assets/500453a0-420f-4cea-b95e-7375feca3ad2)

Here we have to pick which type of interface the machine is using. Since i have the agent configured, I pick Agent.

![Pasted image 20250512105040](https://github.com/user-attachments/assets/d39c0fd6-6608-4dfc-b25a-ac38116ec7f9)

Now i have to enter the IP of the machine that is also used by Zabbix Agent (important if the same machine has multiple IP) and i leave the port by default (must match the ListenPort in Zabbix Agent configuration) and click Add

![Pasted image 20250512105138](https://github.com/user-attachments/assets/dd73bcde-95d8-48fd-acad-974b6cf76158)

Congratulations, the host has been successfully added!

![Pasted image 20250512105220](https://github.com/user-attachments/assets/4d388e18-fab0-4c22-9f6b-cb389ae13853)
