## Port Scanning one-liners, for outputting formatted .txt files for use
- nmap scan for active hosts, **nmap 10.0.5.2-50 -sP -oG - | awk '/Up$/{print $2}' > sweep.txt**
- This line runs a port scan for active hosts with -sP, uses -oG - for grep formatting, then used awk to format out all but the IP's and overwrites sweep.txt
- For fping to search for activ hosts use **sudo fping -g 10.0.5.2 10.0.5.50 -q -a**
- Thus runs fping active host scan, then quiets all outputs, and reenables outputs for hosts that are up

## Trials and Tribulations
- Lots of attempts with syntax and formmating in both commands
- Never used awk before, learned how to use it (very roughly) for filtering multi line outputs
- Learned how to switch fping properly for friendly outputs

