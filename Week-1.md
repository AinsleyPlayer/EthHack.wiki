Codes:

for ip in $(seq 2 50); do ping -c 1 -W 1 10.0.5.$ip | grep "64 bytes" | cut -d " " -f 4 | tr -d ":" >> sweep.txt; done


sudo fping -a -g 10.0.5.2 10.0.5.50 2>/dev/null > sweep2.txt


sudo nmap -n -vv -sn 10.0.5.2-50 | grep "Nmap scan report for" | awk '{print $5}' | sudo tee sweep3.txt 


Reflection:

This lab was pretty direct, I had stumbled when forgetting sudo a few times, then eventually realized I had spelled nmap as mnap. 