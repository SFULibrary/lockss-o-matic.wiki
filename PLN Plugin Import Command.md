# Setup and Use of the PLN Plugin Import Command

**Note: Importing PLN plugins is required before importing the titledb file(s).**

Upload the PLN Plugin JAR files to a directory on the server, and run this import command from the root of the LOCKSSOMatic directory:

`php app/console lockssomatic:plnpluginimport [PATH_TO_PLUGIN_JARS]`

The command will output the number of plugin JAR files found in the directory and wether each one was imported:

```
[15:54:18][mjoyce@carl lom]$ ./app/console lockssomatic:plnpluginimport ~/pln-im
port-data/Alliance\ Plugins
There are 57 JAR files in the directory.
Imported AlaskaStateDocsPlugin.jar
Imported AnthroSourcePlugin.jar
...
 ** Error processing CoActionPublishingPlugin.jar: No PluginConfigProps element.
Imported CopernicusPublicationsPlugin.jar
...
```

Once complete, the plugins and plugin properties will be available through the LOCKSSOMatic web interface.