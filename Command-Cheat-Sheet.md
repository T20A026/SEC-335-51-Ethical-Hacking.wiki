# Command Cheat Sheet



### Cut 

The following command, will cut the deliminator, and everything before it

```| cut -d ':' -f 2```

### Sort

The sort command, used alone will order the output in alphabetical order. Great for use with ```uniq -c```


### uniq

Using the following command, will count how many occurrences of a word happen, and place  a number before one of each entry in the output

```uniq -c``` 

Before:

![image](https://github.com/T20A026/SEC-335-51-Ethical-Hacking/assets/70958837/330491ba-641d-4d60-ad06-9063184ee09b)

After:

![image](https://github.com/T20A026/SEC-335-51-Ethical-Hacking/assets/70958837/04e3ffdd-d5c7-4f96-b87a-9633fda6ad41)


## tshark

### Specify a specific interface on the host to listen from:

```tshark -i ensXX```

### Write to and from files for later review

To Write: ```tshark -w CAPTURE.pcap``` 

To Read: ```tshark -r CAPTURE.pcap```

### To Specify a packet count

X= packet count ```tshark -c X```

### To show addresses, not names

```tcpdump -n```

### To show packets in ASCII

```tcpdump -A```

### To Show in hex

```tcpdump -XX```

### To show ethernet headers

```tcpdump -e```

### To show Time to Live

```tcpdump -ttt```

### To find packets larger the a defined size

```tcpdump greater XXXX```

### To find packets based on protocol

```tcpdump "command" arp```








