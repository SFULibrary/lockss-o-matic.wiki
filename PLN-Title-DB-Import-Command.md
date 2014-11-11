# Setup and Use of the PLN Title DB Import Command

**Note: Importing PLN plugins is required before importing the titledb file(s).**

Upload the XML file containing the titles db to the server and execute the import command from the LOCKSSOMatic root directory:

``` 
[15:54:35][mjoyce@carl lom]$ ./app/console lockssomatic:plntitledbimport ~/pln-import-data/alliance.xml
```

The command make take some time, but should report it's progress:

```
Found 60145 title elements.
 200 / 60145 - 41M/512M
 400 / 60145 - 41M/512M
 600 / 60145 - 42M/512M
```

Each line of the report is _AUs imported_ / _Total AUs found_ - _memory used_ / _memory available_. Any errors during the import will be reported once it is finished.