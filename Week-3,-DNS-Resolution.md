## Useful one-liners for dns probing and resolution
- ```sudo nmap -sL 10.0.0.1-254 --dns-server 10.0.0.1 | awk '{print $5}' | grep -wv -e 10 -e addresses -e namp``` allows you to run a name lookup on a range of IP's against a know DNS server
- ```cat zt.txt | awk '{print $1 $5}' | grep -v ";" | grep -wv -e "^$"``` lists name and dns entries in a txt file formatted by nmap
- ```sudo nmap 10.0.5.1-254 -p 53 --open -oG | awk '/Up$/{print $2}'``` scans a whole IP range looking for devices with a service on the specified port, in this case 53 which is DNS

## Reflections
- This week was interesting, I got a brush up on my bash scripting, and I learned a great deal about awk, and grep formatting for text files, and command outputs. I definitely got stuck for a bit on the for loop for testing while IP ranges, but i ended up figuring it out with a little help from bash documentation.