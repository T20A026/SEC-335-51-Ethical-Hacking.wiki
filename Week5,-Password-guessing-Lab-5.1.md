## dirb
- Dirb is a useful utility used for searching through possible directories within a web server using a dictionary file.
- Command usage: ```sudo dirb http://webserver /usr/home/my/dictionary.txt```

## cewl 
- cewl is a tool used for scraping websites for words to be used in a wordlist
- Command usage ```cewl http://webserver/dir/dir -d (depth) >> output.txt```

## rsmangler
- rsmagler is used to "mangle" words in a wordlist in an attempt to create password variations of the words
- Command usage (in this lab) ```sudo rsmangler --file origonal.txt -m (minimum length) -x (max length) -l -s -e -i -p -u -a --output newwordlist.txt```

