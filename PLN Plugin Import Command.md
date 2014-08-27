# Setup and Use of the PLN Plugin Import Command

Note: Importing PLN plugins is required before importing the titledb file(s).

Inside the tmp/ folder, create a directory pluginimport/  with subdirectories input/ output/  Make sure that these directories are ready and writable by Symfony.

Upload the PLN Plugin JAR files to PATH_TO_PLUGIN_JARS to the server.  Note that PATH_TO_PLUGIN_JARS is a fully qualified path at this time.

To import the PLN Plugins, cd to the main lockss-o-matic directory in your terminal of choice and run:

`php app/console lockssomatic:plnpluginimport [PATH_TO_PLUGIN_JARS]`

You should see a count of the plugin JARS placed in PATH_TO_PLUGIN_JARS and messages indicating that the given plugins were imported.

