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


Then run an nmap scan against the rds tcp port from the Kali box. The RDP port is 3389, so we want to use that.

![{0F9F285B-DC6F-47E5-90F0-F7ABAF8E896F}](https://github.com/user-attachments/assets/cf188632-14a6-4f03-b697-a7c423952bd3)


We need to install RDP on Kali, to do so, run the commands `sudo apt install freerdp2-x11` and to check run the command `sudo apt list --installed`. 


To run freedrp itself, we run the command `xfreerdp 10.0.17.110:3389`.

![{7B583EA2-F8FE-4FA3-9C87-47D3194A625B}](https://github.com/user-attachments/assets/1845f09b-63fe-4519-b463-43c529b79eda)

When you run that a pop up will occur allowing you to log into the Windows box.

![{3AAC3B58-5238-4AD3-AB52-6A2F3F89F9F4}](https://github.com/user-attachments/assets/b8c92c94-d428-4810-823e-f4afcaf75b09)



***

## Version Detection/OS Detection/Script Scanning and traceroute

We can also use nmap to get specific version information about a system. Run the command shown below.

![{A80DC015-07D3-45DD-A01F-26ED20C9632B}](https://github.com/user-attachments/assets/680664da-2948-483e-89cb-4f803ffc203e)


To get even more information, run the command down below, keep in mind that the OS detectiion is not good, but the rdp-ntlm-info gives some very good information.

![{78E1F3DC-5669-4D1D-B760-B74696887053}](https://github.com/user-attachments/assets/ff5a2423-9240-4f8c-83f8-c38280d14be4)


Now we will nmap scan against our Windows 10 system for tcp ports 1-6000.

![{B195E28D-8697-4EE5-930D-5F9D54B198D0}](https://github.com/user-attachments/assets/e7d13427-d7fb-4cf5-81d8-c4c2a6e24e68)


***

## More Open Ports

We will turn on file and print sharing. To get here go from Control Panel > Network and Internet > Network and Sharing Center > Change advanced sharing settings, and turn on network discovery and file and printer sharing.

![{5E21D04E-FB04-4C6E-A315-ED941CDB17D0}](https://github.com/user-attachments/assets/35bcbdda-c8ed-4d27-90bd-94288aa312fd)

Now with that on we will rescan ports 1-6000(3 new ports are shown).

![{5D06A22C-3A91-47DA-9260-4CDA5A34EB72}](https://github.com/user-attachments/assets/1b4051d7-60ef-40e4-830f-8114a5b87cf0)


We will also run a version scan with the ports found in the image above.

![{849242BC-CA5E-456A-96AB-7B0F72E17A52}](https://github.com/user-attachments/assets/af54c358-c8ae-4c5d-8c28-c14c8b355235)

Lastly, we will be increasing the output by running OS Detection, Version Detection, Script Scanning and traceroute against the exposed ports from your previous scan. 

![{0FF0617D-5BD8-4010-A521-694757650084}](https://github.com/user-attachments/assets/0e9e295e-3814-4df1-bcc9-c6425d2b79be)

![{49004330-AB68-47F1-BBF2-263F243B83B0}](https://github.com/user-attachments/assets/d21a763f-533e-4bb2-b497-30489113b087)



***


### Reflection

In this assignment we ran several scans, used Remote Desktop, and further added onto more nmap scans. Finding the port for remote desktop was easily found with a google search, and the nmap commands were easy to get a grasp on and run as well.