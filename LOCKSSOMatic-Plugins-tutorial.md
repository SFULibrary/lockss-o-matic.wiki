# Creating a LOM Plugin

This tutorial will walk through creating a new plugin, AusByTitle,
which will organize archival units by matching content titles against
regular expressions.

The plugin will work with the SWORD API, interacting with the service
document and deposit actions.

## Deposit

The plugin will listen for deposit events (sword.depositcontent is
fired once for each content item), and add content to archival units
based on the title of the deposited content. In order to do that, the
plugin must have title information in the deposit XML. Plugins can
declare the information they require in a service document.

## Service Document

The plugin will add a bit of XML to the SWORD service document - just
enough to describe itself and the information it needs in order to
function. The plugin will listen for an event (sword.servicedoc) and
inject a little XML into the output.

## Structure

A minimal plugin consists of two files:

 * a plugin.yml file describing the plugin to the Symfony framework,
   and
 * a PHP file with one class with the code for the plugin.

Other files can be added to the plugin directory. In particular, if a
plugin directory has a settings.yml file, it will be parsed and its
content available via the plugin's getSetting($key) method.

## To the codering

Create a new directory for the plugin:

       src/LOCKSSOMatic/PluginBundle/Plugins/ausbytitle

All the plugin code and configuration will live in this directory.

### plugin.yml

Create plugin.yml file in that directory. Its contents should look
something like this:

``` yaml

# LOCKSSOMatic plugins are defined as services in Symfony.
services:
    # this is the plugin identifier.
    lomplugin.aus.title:
        # The PHP Class to load as the plugin. It contains all the methods called as event listeners.
        class: LOCKSSOMatic\PluginBundle\Plugins\ausbytitle\AusByTitle
        # These are object methods in the class, and are called automatically by Symfony.
        calls:
            # plugins need to access the symfony container to interact with the database.
          - [ setContainer,[ @service_container ] ]
            # plugins must be able to report their own serviceId (as defined above).
          - [ setPluginId,[ "lomplugin.aus.title" ] ]
        # tags are used to organize the plugins.
        tags:
              # Each plugin MUST be tagged with lomplugin.plugin for it to be found.
            - { name: lomplugin.plugin }
              # The next two tags define the methods called when an event is fired.
            - { name: kernel.event_listener, event: sword.servicedoc, method: onServiceDocument }
            - { name: kernel.event_listener, event: sword.depositcontent, method: onDepositContent }
```

### PHP Class

Create a PHP class in the plugin directory which extends
AbstractPlugin. The class name and namespace must match the class: key
in the plugin.yml file. You must supply the getDescription() and
getName() methods.

``` php
namespace LOCKSSOMatic\PluginBundle\Plugins\ausbytitle;

use LOCKSSOMatic\PluginBundle\Plugins\AbstractPlugin;

class AusByTitle extends AbstractPlugin
{
    public function getDescription()
    {
        return "Organize archival units by content title";
    }

    public function getName()
    {
        return "AusByTitle";
    }
}
```

getDescription() and getName() are the only required methods for a plugin. It should now be listed in the plugins manager page at /web/app_dev.php/plugins_manager/. You may need to clear the symfony cache for it to be listed. Symfony has a command to do that: `php app/console cache:clear`

### Add methods to the class

The onServiceDocument() method is quite simple: it receives a ServiceDocumentEvent object which contains some XML, and adds an element to it:

``` php
    public function onServiceDocument(ServiceDocumentEvent $event)
    {
        /** @var SimpleXMLElement */
        $xml = $event->getXml();

        /** @var SimpleXMLElement */
        $plugin = $xml->addChild('plugin', null, Namespaces::LOM);
        $plugin->addAttribute('attributes', 'size, title');
        $plugin->addAttribute('pluginId', $this->getPluginId());
    }
```

Other plugins may have already processed the event and added their own elements - be sure not to mangle any of the existing XML in the event, only add to it.

When a client requests the service document via the SWORD API, it will include a lom:plugin element for this plugin: `<lom:plugin pluginid="lomplugin.aus.title" attributes="size, title" />` The client must understand that it must provide the size and title attributes in order to use this plugin.


