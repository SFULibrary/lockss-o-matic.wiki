# LOCKSSOMatic Plugins

LOCKSSOMatic supports some very simple plugins. They are configured defined as Symfony event listener services with a very specific structure: Each plugin is one or more PHP files and and a plugin.yml file to configure it and make it available to Symfony.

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