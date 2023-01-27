## Nmap Discovery :
sudo nmap 10.129.2.28 --top-ports=10 

sudo nmap 10.129.2.28 -p 21 --packet-trace -Pn -n --disable-arp-ping

sudo nmap 10.129.2.28 -p 443 --packet-trace --disable-arp-ping -Pn -n --reason -sT 

sudo nmap 10.129.2.28 -F -sU

sudo nmap 10.129.2.28 -sU -Pn -n --disable-arp-ping --packet-trace -p 137 --reason

sudo nmap 10.129.2.28 -Pn -n --disable-arp-ping --packet-trace -p 445 --reason  -sV


sudo nmap -sV -p-65000 -n 10.129.192.47

### You can specify the output using : _-oA target_

## For documentations it's recommended to use XML format and transform it to html.
xsltproc target.xml -o target.html

## For more insides visit the nmap manual :
https://nmap.org/book/host-discovery-strategies.html
