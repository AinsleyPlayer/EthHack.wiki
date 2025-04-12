For this assignment we will be running several commands and having our Kali and Windows boxes interact with FreeRDP, nmap, etc. 


We want to start off by knowing our Windows IP address, so run the command `ipconfig` in Command Prompt.

![{EE5B23ED-ABF6-4ADB-AC84-2C6F02CE6A4A}](https://github.com/user-attachments/assets/13e959a5-ddbe-44b6-83bc-5c4cba440ecf)


We want to see if Kali can ping our Windows box (which will fail) then try to see if Windows can ping Kali (which will work)

![{8A1F9783-6F7D-4E41-9D17-DF050D18F02E}](https://github.com/user-attachments/assets/80ae5ef7-1a1e-4e4b-ba2a-87c740e256b6)


![{CE633C2E-0245-4518-AA78-AA90A4709550}](https://github.com/user-attachments/assets/df6f7702-f963-4076-a120-93cb11c365d8)



Open Wireshark on our Kali box (on eth0) and see the network traffic from the Windows ip address (make a filter for this)


![{FA659C55-24B0-487E-950D-D64CDA86EB88}](https://github.com/user-attachments/assets/a13868da-4b6d-4908-92ee-d96c472dc06a)



