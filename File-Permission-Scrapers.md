## File Permission scrapers

The following command searches the specified dir for files with global write permissions and removed Permission Denied files:

```find / -perm /o=w -type f -print 2>/dev/null```

The following command outputs running processes, and their file locations:

```find / -perm -4000 2>/dev/null```