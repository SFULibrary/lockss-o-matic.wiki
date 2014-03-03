LOCKSS-O-Matic writes out the configuration files used by a Private LOCKSS Network using the following directory structure:

```
/LOCKSS-O-Matic web root
	/plnconfigs
		/pln1
		/pln2
			.htaccess
			/properties
				lockss.xml
			/plugins
				pluginfoo.jar
				pluginbar.jar
			/titledbs
				/content_owner1
					/content_provider1
					/content_provider2
						titledb_1.xml
						titledb_2.xml
						titledb_3.xml
					/content_provider3
			/manifests
				/content_provider1
				/content_provider2
					au_1.html
					au_2.html
					au_3.html
					au_4.html
					au_5.html
				/content_provider3
			/content_owner2
			/content_owner3
		/pln3
```

Each PLN’s top-level folder will have an .htaccess file blocking all IPs other than those of LOCKSS boxes in that network.