This tutorial shows how to use MiniCPS (Python3 Version) to simulate a subprocess of a Water Deposit testbed. In particular, we demonstrate basic controls through simulated PLCs, the network traffic, and simple physical layer simulation. We now provide:


* A list of the pre-requisites to run the tutorial
* A brief system overview
* Step-by-step instructions to run and modify the simulation


### Prerequisites
This tutorial assumes that the reader has a basic understanding of python 3.x, has familiarly with Linux OS, bash, Mininet and has a basic understanding of networking tools such as: wireshark, ip and nmap.


### System Overview
This tutorial is based on the Water Deposit testbed, which was developed in Cybercamp19 Hackathon. 


Water Deposit subprocess are the followings:
* 
*

### Supply and Storage control

### MiniCPS simulation
1. Run `python init.py` script to generate the SQLite database containing the state information.
2. Run `sudo python run.py`
3. Execute `xterm plc2` inside the mininet terminal in order to access plc2
4. Run `python plc2.py` inside xterm terminal. You just started your fist PLC!!! :)
5. Come back to mininet terminal and access plc1, `xterm plc1`
6. Run `python plc1.py` insede xterm terminal of plc1
7. Come back to mininet terminal and access s1, `xterm s1`
8. Run `python physical_process.py` 

### Launching Scada Controller
Outside mininet and xterm consoles, just run `python scada.py`. You should have now a website running on _http://localhost:5000/_

### Instability  
It is possible that doing some attacks reverberate in the stability of the system. If any scripts are halted just relaunch the script. Also, remember that plc2 should be running before plc1. plc1 connects to plc2. 
