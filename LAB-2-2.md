Host discovery via TCP scanning, at the fastest speed.
In this case, the target was the 192.168.4.240/28 network.
Here is the command: 'sudo nmap -sT -T5 192.168.4.240/28'

Sudo may only be required for certain commands but it's still good practice to elevate. 
Especially since it can get annoying to retype the command with sudo privileges after the fact.

nmap: nmap itself. Only calling nmap without any flags or switches will bring up the help/man page.
-sT: This is referring to 'scan type TCP'. Meaning, it scans all TCP ports.
-T5: This is the speed at which the scanning will occur. Goes from -T0 to -T5, slowest to fastest. Be mindful of the faster mode being 'loud' in the network traffic.
Finally there's the target. Either a specific IP, a network with CIDR, or a target list.

-iL takes a file with IP targets in a list format, one line for each IP.
-sV tells nmap to detect services on ports.
-p is used to specify the ports. Either a single port (-p 80 as an example) or a range (-p0-10000). By default, it scans all ~65K ports.
-O is for enabling Operating System fingerprinting. It is very important to know this is a CAPITAL OH rather than a LOWERCASE OH or a ZERO.
I made the mistake of thinking -O was actually -o in the slides. -o is used for outputting the results.

The -fping switch is used to find any live hosts on a target network. This is done by sending out ICMP packets with the Type set to 8 (Echo (ping) request) for the sending system, and the response as a Type 0 (Echo (ping) reply) from the target network or system.