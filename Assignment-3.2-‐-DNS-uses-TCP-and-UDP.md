## Assignment 3.2 - DNS Uses both UDP and TCP

Run nmap against 10.0.5.22 in such a way that both tcp/53 and udp/53 are checked.

![{5ED3E496-FB29-47BC-851F-26FD6A887F36}](https://github.com/user-attachments/assets/99775e88-ad8e-412e-b5b3-9adabdb772bf)


Using Wireshark, create a capture filter for port 53 in interface wg0 (remember this is not a display filter)

### Deliverable 1  

Run nslookup against 10.0.5.21 using the dns server 10.0.5.22.  Provide a screenshot showing the traffic similar to the one below that shows your nslookup command and an indication the protocol is UDP.

![{D7950B06-4E02-4FCA-8F65-8EB3E028C196}](https://github.com/user-attachments/assets/912e90e8-2f53-4949-86da-68db20eae291)



***

### Deliverable 2

Coax nslookup to use tcp and repeat the lookup, continuing to capture packets to tcp/udp 53.

![{E86B2DD2-974F-401D-A36C-829B320D6E2A}](https://github.com/user-attachments/assets/b8913edc-f9cd-4d0a-a422-fe81111fe24e)

![{473166C9-8413-440A-ACE9-578AFCD7DF28}](https://github.com/user-attachments/assets/20632a41-6c92-4349-8b65-193a150c8c79)



***


### Deliverable 3

Change your capture so that you are monitoring eth0 using the same port 53 capture filter. Repeat the zone transfer from zonetransfer.me from Activity 3.1

![{1D2D783D-C90D-4F50-8670-5962FD0FE0F0}](https://github.com/user-attachments/assets/41ef9aa4-0718-4e72-9b7b-9017337194fb)
