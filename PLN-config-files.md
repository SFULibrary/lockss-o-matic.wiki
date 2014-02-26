```
/LOCKSS-O-Matic web root
	/pln1
	/pln2
        .htaccess
		/properties
			lockss.xml
			/plugins
				example.jar
		/content_owner1
			/content_provider1
			/content_provider2
				/titlesdb
					titlesdb.xml
			/content_provider3
		/content_owner2
		/content_owner3
	/pln3
```

Each PLN’s folder needs to have an .htaccess file blocking all IPs other than those of the PLN boxes.