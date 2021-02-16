Lab 2-1 was all about using NMAP and capturing the packets to see what is inside of them. 
Knowing how it works internally is good!

If you want to do a sweep for live hosts on a network, use 'nmap -fping [TARGET]' 

If you want to know as quickly as possible the ports that are open on the target network, then use 'sudo nmap -sF [TARGET]'
This sends out FIN flagged TCP packets before establishing any kind of connection which makes it incredibly easy to sort through only the responses with open ports. No response means that the port isn't open, while an RST response means it is!