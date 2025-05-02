# Setup:
Creating an item, which indicates what information we're looking for
![Pasted image 20250410085104](https://github.com/user-attachments/assets/6ee7ebfc-efcb-4a1c-8183-615116b3a1a1)

Here we can test our item, to see if it gives us the correct output and if there's no issues with the item
![Pasted image 20250410085202](https://github.com/user-attachments/assets/63a42bb9-af7a-49b7-9e6f-e0588c80b620)

Creating a trigger, which will inform us if something is wrong.
This expression will check the minimal value it recieves of the last 3 checks, and if it's not equals 0, then Zabbix will create a problem on the dashboard (i.e. if 2 values are 6, but the 3rd one is 0 - the trigger won't react, which relieves some load on the server if the downtime is low enough and the problem resolves itself)

![Pasted image 20250410085249](https://github.com/user-attachments/assets/262f75b9-4652-4793-8928-e071bf25c627)

Here we can create an action that will be taken. In my case if event name contains "W32Time" (indicating there might be an issue) then it will run a specified script.
![Pasted image 20250410085328](https://github.com/user-attachments/assets/5cbdd1a9-8bb7-43a2-9afd-da0d49d95449)
![Pasted image 20250410085344](https://github.com/user-attachments/assets/ce4dab01-efec-4a3f-816b-91e1fa49eb02)

Here's the script itself. It will start the service W32Time
![Pasted image 20250410085411](https://github.com/user-attachments/assets/4a105c7d-931e-4d59-ae2b-76c21346f52f)

Extrait of log, showing it works:
![Pasted image 20250410092434](https://github.com/user-attachments/assets/666deb28-eb31-4ba9-a8f4-1553da97ecf2)

### Status codes of service.info used by Zabbix:

```
service.info[service,<param>]
```
  
Information about a service.  

Return value: 
_Integer_ - with `param` as _state_, _startup_; 
_String_ - with `param` as _displayname_, _path_, _user_; 
_Text_ - with `param` as _description_  

#### Specifically for _state_: 

0 - running,

1 - paused, 

2 - start pending, 

3 - pause pending, 

4 - continue pending, 

5 - stop pending, 

6 - stopped, 

7 - unknown, 

255 - no such service  


#### Specifically for _startup_: 

0 - automatic, 

1 - automatic delayed, 

2 - manual, 

3 - disabled, 

4 - unknown, 

5 - automatic trigger start, 

6 - automatic delayed trigger start, 

7 - manual trigger start


Parameters:

- **service** - a real service name or its display name as seen in the MMC Services snap-in;
- **param** - _state_ (default), _displayname_, _path_, _user_, _startup_, or _description_.

Comments:

- Items like `==service.info==[service,state]` and `==service.info==[service]` will return the same information;
- Only with `param` as _state_ this item returns a value for non-existing services (255).

[2 Windows Zabbix agent](https://www.zabbix.com/documentation/7.2/en/manual/config/items/itemtypes/zabbix_agent/win_keys?hl=service.info)

### Status codes by Windows:

Command:
`sc query W32Time`

|Value|Meaning|
|---|---|
|**SERVICE_CONTINUE_PENDING**<br><br>0x00000005|The service continue is pending.|
|**SERVICE_PAUSE_PENDING**<br><br>0x00000006|The service pause is pending.|
|**SERVICE_PAUSED**<br><br>0x00000007|The service is paused.|
|**SERVICE_RUNNING**<br><br>0x00000004|The service is running.|
|**SERVICE_START_PENDING**<br><br>0x00000002|The service is starting.|
|**SERVICE_STOP_PENDING**<br><br>0x00000003|The service is stopping.|
|**SERVICE_STOPPED**<br><br>0x00000001|The service is not running.|

[SERVICE_STATUS (winsvc.h) - Win32 apps | Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/api/winsvc/ns-winsvc-service_status)