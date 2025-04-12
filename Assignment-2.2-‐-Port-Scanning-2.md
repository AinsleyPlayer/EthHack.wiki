For this assignment we will be running several commands and having our Kali and Windows boxes interact with FreeRDP, nmap, etc. 

## ICMP and Windows 10


We want to start off by knowing our Windows IP address, so run the command `ipconfig` in Command Prompt.

![{EE5B23ED-ABF6-4ADB-AC84-2C6F02CE6A4A}](https://github.com/user-attachments/assets/13e959a5-ddbe-44b6-83bc-5c4cba440ecf)


We want to see if Kali can ping our Windows box (which will fail) then try to see if Windows can ping Kali (which will work)

![{8A1F9783-6F7D-4E41-9D17-DF050D18F02E}](https://github.com/user-attachments/assets/80ae5ef7-1a1e-4e4b-ba2a-87c740e256b6)


![{CE633C2E-0245-4518-AA78-AA90A4709550}](https://github.com/user-attachments/assets/df6f7702-f963-4076-a120-93cb11c365d8)



Open Wireshark on our Kali box (on eth0) and see the network traffic.


![{CB7EB999-347A-46CD-B987-83A75618113C}](https://github.com/user-attachments/assets/b2567d18-9e9c-460a-b8c8-34d480f37baa)


Nmap against tcp/9999 and see the results.

![{63497D0C-7FED-4E85-8873-A89691BC054D}](https://github.com/user-attachments/assets/36702fbe-7545-4cb6-97e5-2fbd54a58717)



***


## Remote Desktop

We will be enabling Remote Desktop Services on our Windows 10 box. To do this you want to go into settings, then to Remote Desktop, then click to Enable Remote Desktop!

![{1054A95C-CFB6-48DB-9060-265FE5620258}](https://github.com/user-attachments/assets/3899ad9c-1de1-4292-92f7-eada557cc8cd)


Then run an nmap scan against the rds tcp port from the Kali box.

![{0F9F285B-DC6F-47E5-90F0-F7ABAF8E896F}](https://github.com/user-attachments/assets/cf188632-14a6-4f03-b697-a7c423952bd3)

The RDP port is 3389, so we want

