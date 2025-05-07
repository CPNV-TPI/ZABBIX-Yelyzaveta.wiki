Create an account on notify.events

To start, we need to create a channel

![Pasted image 20250507101611](https://github.com/user-attachments/assets/f5eb1196-5abd-45ca-8583-6fd5277f3853)

Here you can pick any title you want, the one that would describe your channel/its purpose

![Pasted image 20250507101726](https://github.com/user-attachments/assets/0459f61a-8382-4a84-85e1-d12ae5903b17)

Now we need to pick a source, just so we can set up our media type in Zabbix

![Pasted image 20250507101809](https://github.com/user-attachments/assets/cf914319-15cc-4f76-9599-26ae6a0fa94f)

Here we pick Zabbix

![Pasted image 20250507101906](https://github.com/user-attachments/assets/5e9bb838-360e-4e31-8c5f-76ebd5a6465f)

You can adjust the settings how you need them to be, I am leaving the parametes by default

![Pasted image 20250507101951](https://github.com/user-attachments/assets/abbeedc7-67d6-4f15-b5b0-b76b4849a892)

Copy the tocken given to you and follow the instructions

![Pasted image 20250507102105](https://github.com/user-attachments/assets/509e207a-5171-4caa-9d14-502fe7a2fc06)

Import a new media type
Click Import
Choose the .xml file with this content:

[zabbix/webhook/media-type-6.0.xml at master · notify-events/zabbix](https://github.com/notify-events/zabbix/blob/master/webhook/media-type-6.0.xml)

![Pasted image 20250428114012](https://github.com/user-attachments/assets/853a91db-ae32-4a20-bf65-4ec10a7e13fb)


Add the key to the user who has to receive the notifications (MUST have the media type permission)

![Pasted image 20250507102420](https://github.com/user-attachments/assets/f799b2fe-4416-4036-89d2-0108908236ed)


![Pasted image 20250507102551](https://github.com/user-attachments/assets/fda8bc4f-1b71-4fbf-ba7f-3d5b4b8de146)


Now we have to set up Recipients, just so the bot knows where to send the notifications
![Pasted image 20250507102639](https://github.com/user-attachments/assets/af6d1af7-7366-45ec-afff-50e74160a345)

Here we pick Signal

![Pasted image 20250507102720](https://github.com/user-attachments/assets/9eda85d9-5e67-4828-b183-3bc32b32f722)

Depending on the type of notification distribution (private messages or group), copy the corresponding command

![Pasted image 20250507102752](https://github.com/user-attachments/assets/0e8195c7-228d-4dc8-b673-e06b776d5bdb)

Send the copied command to the phone number mentionned above

![Signal_3Gsiwo8NhV 2](https://github.com/user-attachments/assets/deb990d8-bda7-4e61-880b-548db9d98b79)

Congratulations, you have set up your notifications!

![Signal_HQwGPOMGb5 2](https://github.com/user-attachments/assets/c851a740-36f3-4421-964a-f81d07482d17)
