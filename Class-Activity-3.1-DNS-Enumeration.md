Done with Ainsley and Sebastian

## portscanner

In lab 2.1 we used a technique to port scan using bash.  With a partner, revise your code to repeat this scan against 10.0.5.0/24, targeting the TCP port associated with DNS.  Pass a network prefix like (10.0.5) and a port (53) and scan from .1 through .254 on the network for DNS.

### Deliverable 1
![{E1A462CB-0974-4A2B-87E6-DE9FCC50145B}](https://github.com/user-attachments/assets/1dead06c-95b4-4694-a5d8-a08b157e222a)

Code for scan ( There were other elements of my other portscanner that allowed for the integrity of hostfile and portfile's existance, but they caused the code to crash so we removed them.

### Deliverable 2
![{DB07FEBB-2904-489A-9764-1F0FC70B2258}](https://github.com/user-attachments/assets/1be65ca3-6b0f-4335-99ef-26c519727df8)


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

