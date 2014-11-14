# LOCKSSOMatic Plugins

LOCKSS-O-Matic supports very simple plugins to define what newly registered content is associated with what Archival Unit. The plugins are Symfony event listener services with a very specific structure: Each plugin is one or more PHP files and and a plugin.yml file to configure it and make it available to Symfony. LOCKSS-O-Matic plugins are not related to [LOCKSS plugins](http://plnwiki.lockss.org/wiki/index.php/Plugins/Plugin_XML_Format).

LOCKSSOMaticPluginExtension is responsible for finding the plugins and loading them into Symfony. Right now it only looks in the Plugins/ directory of the PluginBundle. It finds the plugin.yml which defines the plugin as a Symfony service and loads it.

``` yaml
# define a plugin as a service
services:
    # this is the plugin identifier.
    lomplugin.aus.size:
        # The PHP Class to load as the plugin. It contains all the methods called as event listeners.
        class: LOCKSSOMatic\PluginBundle\Plugins\ausbysize\AusBySize
        # These are object methods in the class, and are called automatically by Symfony.
        calls:
            # plugins need to access the symfony container to interact with the database.
          - [ setContainer,[ @service_container ] ]
            # plugins must be able to report their own serviceId (as defined above).
          - [ setPluginId,[ "lomplugin.aus.size" ] ]
        # tags are used to organize the plugins.
        tags:
              # Each plugin MUST be tagged with lomplugin.plugin for it to be found.
            - { name: lomplugin.plugin }
              # The next two tags define the methods called when an event is fired.
            - { name: kernel.event_listener, event: sword.servicedoc, method: onServiceDocument }
            - { name: kernel.event_listener, event: sword.depositcontent, method: onDepositContent }
```

Once a plugin is loaded, Symfony will call a method on it as needed. For example, the plugin above is configured to call the onServiceDocument method when the sword.servicedoc event occurs. That even happens when a SWORD client requests the service document from via the API.

Each event method (e.g. onServiceDocument, onDepositContent) is passed a single event parameter. In the case of the service document method, it is passed a ServiceDocumentEvent object. The event handler/listener interacts with the event object and other parts of the system to do its job.

By way of example, this event listener adds a new XML element to whatever is already in service document's XML:

``` php
    /**
     * This method is automatically called when a service document
     * is requested.
     * 
     * @param ServiceDocumentEvent $event
     */
    public function onServiceDocument(ServiceDocumentEvent $event)
    {
        /** @var SimpleXMLElement */
        $xml = $event->getXml();
        $plugin = $xml->addChild('plugin', null, Namespaces::LOM);
        $plugin->addAttribute('attributes', 'size');
        $plugin->addAttribute('pluginId', $this->getPluginId());
    }
```