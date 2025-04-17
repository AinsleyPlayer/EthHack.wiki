Done with Ainsley and Sebastian (Some deliverables were completed on my machine, some completed on his)

## portscanner

In lab 2.1 we used a technique to port scan using bash.  With a partner, revise your code to repeat this scan against 10.0.5.0/24, targeting the TCP port associated with DNS.  Pass a network prefix like (10.0.5) and a port (53) and scan from .1 through .254 on the network for DNS.

### Deliverable 1
![{E1A462CB-0974-4A2B-87E6-DE9FCC50145B}](https://github.com/user-attachments/assets/1dead06c-95b4-4694-a5d8-a08b157e222a)

Code for scan ( There were other elements of my other portscanner that allowed for the integrity of hostfile and portfile's existance, but they caused the code to crash so we removed them.

### Deliverable 2
![{DB07FEBB-2904-489A-9764-1F0FC70B2258}](https://github.com/user-attachments/assets/1be65ca3-6b0f-4335-99ef-26c519727df8)


***

## DNS Reverse Lookup

We are going to attempt a zone transfer. This won't work because it is a secured DNS server.

![image](https://github.com/user-attachments/assets/05417f7c-ae16-4491-8b8c-d31811e2f03e)


Now, let's try a reverse lookup.  Take a look at the following nslookup command.  We can force nslookup to use a specific dns server (2) to lookup a host (1)

![image](https://github.com/user-attachments/assets/ab77f5f4-07c3-422d-b7a9-4d076c98960e)

### Deliverable 3

A script that takes a network prefix and a specific dns server in which to perform a lookup.

![image](https://github.com/user-attachments/assets/8652d5ea-119c-493c-87ab-a20a777e80a2)

### Deliverable 4

Code for deliverable above.

![image](https://github.com/user-attachments/assets/d4e40ead-9ba4-429d-91c5-cc0112130c1a)


***
## Using NMAP


### Deliverable 5
Use Nmap to dinf our DNS server, we will need an output that

skips host discovery
uses a grepable output to send results to dns-servers2.txt
only scans for a single tcp port across 10.0.5.0/24
only reports "open" ports


![{E0C8CDA0-6967-442C-8726-708FE9903210}](https://github.com/user-attachments/assets/ef8c0a23-c8e7-4b5d-9ebc-1ec6b1183675)

![{B89E1F6F-6D13-4994-B82B-D6AA3D0EBD5C}](https://github.com/user-attachments/assets/501b28db-e434-4212-9029-e29b39fd3d6e)



***


## Reverse Lookup with NMAP

### Deliverable 6

The following nmap command will use -sL (list targets) while specifying a dns server.


![{C2591DD1-A75E-4620-96FC-D59416737DCA}](https://github.com/user-attachments/assets/5cbb6733-f959-45e3-a6fc-20363a033fe3)


***


## Zone Transfer

Refer to the following site:  [https://digi.ninja/projects/zonetransferme.phpLinks to an external site.](https://digi.ninja/projects/zonetransferme.php).  The documentation is simply outstanding.

This security researcher has kindly set up a weak dns server that allows zone transfer.  We will use the following commands to see what a successful zone transfer looks like.

Find the name servers:

![{B10C72F6-FC03-43DE-8B49-883AE14228D5}](https://github.com/user-attachments/assets/f4b91cd0-850f-4572-9ee7-36a7fb3f2886)


💡Note, in some of the later versions of Kali, you need to hunt down the name servers within very verbose output. 

 
 Attempt the zone transfer:

![{1FA31FA6-B1B9-402A-A533-E598D680AA28}](https://github.com/user-attachments/assets/f96f3d31-3f09-4d73-80f3-0fee294ae0cc)

### Deliverable 7
 zt.txt should have some useful information, see what you can do to parse it in a manner that we have a hostname and associated ip address.


![{D48187F9-2E58-4E37-9259-F727F73354A6}](https://github.com/user-attachments/assets/5a47d9ad-e6c8-4280-9a43-b25eff064ae1)


***

![{4C9A7DA9-2DD4-4E66-84F3-8D685BE294AE}](https://github.com/user-attachments/assets/ee312429-b2ea-4a6b-9f82-c09d3c55e7a7)


## Reflection

This lab provided valuable experience in DNS enumeration, and zone transferring. We were able to successfully create/develop a few bash scripts to scan a /24 subnet for open DNS ports, conducting reverse lookups, and complete a zone transfer. We (Ainsley and Sebastian) have deepened our understanding of how DNS can be leveraged to reveal internal infrastructure details. The process of organizing code, pushing updates to GitHub, and structuring repositories also reinforced good development and collaboration practices. Although the secured DNS server blocked zone transfers as expected, exploring a purposely vulnerable DNS server at [zonetransfer.me](http://zonetransfer.me/) illustrated the potential risks of misconfigurations. Overall, this lab emphasized the importance of DNS in penetration testing and the power of scripting and tools like nmap to automate and streamline enumeration tasks.