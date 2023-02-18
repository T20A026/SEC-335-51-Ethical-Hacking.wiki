## Port Scanning one-liners, for outputting formatted .txt files for use
- nmap scan for active hosts, **nmap 10.0.5.2-50 -sP -oG - | awk '/Up$/{print $2}' > sweep.txt**
- This line runs a port scan for active hosts with -sP, uses -oG - for grep formatting, then used awk to format out all but the IP's and overwrites sweep.txt
- For fping to search for activ hosts use **sudo fping -g 10.0.5.2 10.0.5.50 -q -a**
- Thus runs fping active host scan, then quiets all outputs, and reenables outputs for hosts that are up

## Nmap synax and commands
- Nmap can be used with many options, some useful ones are as following
- **-A** enables OS Detection, tracerout, script scanning, and version detection. This includes device NET-bios names, and time
- **-sV** is used to show port, state, service, and version
- **-p x-x** is used to scan one or more ports either specified individually with comma, or in a range
- **-TX** allows you to adjust the intensity of the scan either making it slower or quicker, but also less or more detectable
- Just running nmap with no arguments returns a very useful list of additional options. 

## Dirb basic command
- ```sudo dirb http://X.X.X.X/ /DICTIONARY/``` letx you scan through website directories using a dictionary
- Default dictionary of dirb is /usr/share/wordlists/dirb/common.txt

## Trials and Tribulations
- Lots of attempts with syntax and formmating in both commands
- Never used awk before, learned how to use it (very roughly) for filtering multi line outputs
- Learned how to switch fping properly for friendly outputs
- The biggest runin I had with this week was just learning nmap cmd commands

