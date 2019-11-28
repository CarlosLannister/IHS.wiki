# Nmap 

## Discover assets
nmap -sP 192.168.1.0/24

## Modbus
nmap --script modbus-discover.nse --script-args='modbus-discover.aggressive=true' -p PORTS plc1

# Wireshark 
What is EtherNetIP-2?