# Nmap Discovery :
## General :
Nmap is a powerful tool that can be used for host discovery on a network. Host discovery is the process of determining which systems are currently online on a network. This is important when conducting a penetration test, as it allows you to identify which systems you can interact with.

Nmap provides several options for host discovery, including using ICMP echo requests, which are the most effective method. When using this method, Nmap sends an ICMP echo request packet to the target system and waits for a response. If a response is received, the system is considered to be online.

Another method of host discovery is to scan a network range. This can be done by specifying the network range in CIDR notation, such as 10.129.2.0/24. The command for this would be: **_sudo nmap 10.129.2.0/24 -sn -oA tnet | grep for | cut -d" " -f5_** This command will scan the entire range and output the results to a file named 'tnet'.

It's also possible to scan an IP list. This can be useful if you have a predefined list of IP addresses that you want to scan. For example, if you have a list of IP addresses in a file named 'hosts.lst', the command would be: **_sudo nmap -sn -oA tnet -iL hosts.lst | grep for | cut -d" " -f5_**

If you want to scan multiple IP addresses, you can specify them directly in the command, for example: **_sudo nmap -sn -oA tnet 10.129.2.18 10.129.2.19 10.129.2.20| grep for | cut -d" " -f5_**

Alternatively, you can specify a range of IP addresses in a single octet, **_such as sudo nmap -sn -oA tnet 10.129.2.18-20| grep for | cut -d" " -f5_**

Lastly, you can also scan a single IP address, for example **_sudo nmap 10.129.2.18 -sn -oA host_** This command will scan the single IP address and output the results to a file named 'host'.

It's important to note that some hosts may be configured to ignore ICMP echo requests, in this case the host will be considered inactive. To bypass this issue, you can use other techniques like using the option **-Pn** to disable host discovery with ICMP echo request, or use the option **-sS** to perform a SYN scan which is less detectable.

It's also recommended to store every single scan for later comparison, documentation, and reporting.
### More Used and Practical Examples:

_**sudo nmap 10.129.2.28 --top-ports=10**_

_**sudo nmap 10.129.2.28 -p 21 --packet-trace -Pn -n --disable-arp-ping**_

_**sudo nmap 10.129.2.28 -p 443 --packet-trace --disable-arp-ping -Pn -n --reason -sT**_

_**sudo nmap 10.129.2.28 -F -sU**_

_**sudo nmap 10.129.2.28 -sU -Pn -n --disable-arp-ping --packet-trace -p 137 --reason**_

_**sudo nmap 10.129.2.28 -Pn -n --disable-arp-ping --packet-trace -p 445 --reason  -sV**_

_**sudo nmap -sV -p-65000 -n 10.129.192.47**_

### You can specify the output using : 

_-oA target_

## Performance:

When performing scans on a large network or in environments with limited network bandwidth, the performance of the scan can have a significant impact on the outcome. There are various options available in Nmap that allow you to control the speed and frequency of the scan, such as the **-T** option for specifying the scan intensity (1-5), **--min-parallelism** for determining the number of packets sent simultaneously, and **--max-rtt-timeout** for setting timeouts on test packets. Additionally, options like **--min-rate** and **--max-retries** can be used to control the number of packets sent and retries for scanned ports. However, it's important to note that using these options to optimize scan performance may also result in missing some information or false negatives.

### More Used and Practical Examples:

_**sudo nmap 10.129.2.0/24 -F --initial-rtt-timeout 50ms --max-rtt-timeout 100ms**_

_**sudo nmap 10.129.2.0/24 -F --max-retries 0 | grep "/tcp" | wc -l**_

_**sudo nmap 10.129.2.0/24 -F -oN tnet.minrate300 --min-rate 300**_

## Firewall and IDS/IPS Evasion:
****SYN-scan:**** sudo nmap 10.129.2.28 -p 21,22,25 -sS -Pn -n --disable-arp-ping --packet-trace

****ACK-Scan:****  sudo nmap 10.129.2.28 -p 21,22,25 -sA -Pn -n --disable-arp-ping --packet-trace

****Decoys  :****    sudo nmap 10.129.2.28 -p 80 -sS -Pn -n --disable-arp-ping --packet-trace -D RND:5

****FW-rules:****  sudo nmap 10.129.2.28 -n -Pn -p445 -O

****Diff-IP :****   sudo nmap 10.129.2.28 -n -Pn -p 445 -O -S 10.129.2.200 -e tun0

### For stealth enumeration you can use :

**_sudo nmap -f -sS IP -p-_**

**-f** stands for fragmentation.

Or you can use decoy and proxies like (hidemyass proxy)

**sudo nmap -D HIDDEN_IP IP**

or

**_sudo nmap -proxies proxy_server IP_**

### **Note**

For absolute stealth scanning it is recommended to lower the time frame between each request using the following:

**_sudo nmap -T0-5_**

While 0 is the slowest and 5 is the insane scan which is mostly used only in white box testing.




## Note:
For documentations and report writing, it's recommended to use XML format and transform it to HTML.

xsltproc target.xml -o target.html

## For more insides visit the nmap manual :
https://nmap.org/book/host-discovery-strategies.html

https://nmap.org/book/man-performance.html
