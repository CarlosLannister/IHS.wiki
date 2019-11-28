# Nmap 

## Discover assets
nmap -sP 192.168.1.0/24

## Modbus port discover
nmap --script modbus-discover.nse --script-args='modbus-discover.aggressive=true' -p 44818 plc1

## Future attacks
Read flag from tag using wireshark - low (just read the tag in wireshark)


Man in the middle to modify tag values and kill the system - medium (understand how the modbus protocol incapsules the values in EtherNet/IP)


Same as before but without triggering the alert system - hard (Understand how the swat system works)


Command injection to HMI - medium


DoS flood - Medium


Underflow


Overflow


# Wireshark 
What is EtherNetIP-2?