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

The plugin will need to respond to two events, so it will need two methods.

**onServiceDocument**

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

You can test it out with `curl`:

``` sh
curl -H 'X-On-Behalf-Of: a1c999bc-c8dc-48d7-81be-36607ad7a7db' http://lom.dev/web/app_dev.php/api/sword/2.0/sd-iri
```

The string in the on-behalf-of header is a content provider's UUID from the database. You may need to create a content provider. The service document response is (for example)

``` xml
<service xmlns:dcterms="http://purl.org/dc/terms/"
    xmlns:sword="http://purl.org/net/sword/"
    xmlns:atom="http://www.w3.org/2005/Atom"
    xmlns:lom="http://lockssomatic.info/SWORD2"
    xmlns="http://www.w3.org/2007/app">
    <sword:version>2.0</sword:version>
    <sword:maxUploadSize>1000</sword:maxUploadSize>
    <lom:uploadChecksumType>md5</lom:uploadChecksumType>
    <workspace>
        <atom:title>Example LOM instance name</atom:title>     
        <collection href="http://lom.dev/web/app_dev.php/api/sword/2.0/col-iri/a1c999bc-c8dc-48d7-81be-36607ad7a7db">
            <atom:title>Test provider</atom:title>
            <accept>application/atom+xml;type=entry</accept> 
            <sword:mediation>true</sword:mediation>
                            <lom:plugin pluginid="lomplugin.aus.size" attributes="size" />
                            <lom:plugin pluginid="lomplugin.aus.title" attributes="size, title" />
                            <lom:plugin pluginid="lomplugin.aus.type" attributes="size, mimetype" />
                            <lom:plugin pluginid="lomplugin.aus.year" attributes="year" />
                    </collection>        
    </workspace>            
</service>
```

**onDepositContent**

The onDepositContent method is called once for each lom:content element in a deposit XML document. It is passed a DepositContentEvent object which contains a Deposits object, the XML for the content element, and the plugin name as specified by the deposit document.

The method will perform the following actions:

1. Check that the plugin name matches the plugin name in the event.
1. Attempt to match the content title against a regular expression from settings.yml
  1. If the title matched a regular expression, add the content to the corresponding AU
  1. If the title didn't match any regular expression, add the content to a catchall AU.

_Checking the event's plugin name_

There are many plugins available for depositing content, but only one can be active for any plugin. The event object includes the active plugin name for the deposit so that plugins can check if they are active. (In the future it should be easy to have multiple plugins active for a single deposit, so that content can be deposited in multiple AUs.) 

Here's a fully annotated and commented onDepositContent() method:

``` php
    /**
     * A deposit has been received, so process it.
     *
     * @param DepositContentEvent $event
     */
    public function onDepositContent(DepositContentEvent $event)
    {
        // check that the deposit requested this plugin process it.
        if ($event->getPluginName() !== $this->getPluginId()) {
            return;
        }

        /** @var ContentProviders */
        $contentProvider = $event->getContentProvider();

        /** @var Deposits */
        $deposit = $event->getDeposit();

        /** @var SimpleXMLElement */
        $contentXml = $event->getXml();

        // Resepect the maximum AU size for the content provider.
        $maxSize = $contentProvider->getMaxAuSize();
        $contentSize = (string) $contentXml->attributes()->size;

        // get the content title from the deposit XML.
        $contentTitle = (string) $contentXml->attributes()->title;

        // get a list of the regular expressions from settings.yml
        $expressions = $this->getSetting('expressions');

        // attempt to match the content title against a regular expression, and
        // stop at the first match.
        $expr = null;
        for ($i = 0; $i < count($expressions); $i++) {
            if (preg_match($expressions[$i]['regex'], $contentTitle)) {
                $expr = $expressions[$i]['name'];
                break;
            }
        }

        // if there was no match, then fallback to the catchall setting.
        if ($expr === null) {
            $expr = $this->getSetting('catchall');
        }

        // The filter will find all possible matching AUs for the provider
        // and check that they're managed by the plugin.
        $self = $this;
        $filter = function(Aus $au) use($self, $contentSize, $maxSize, $expr) {
            if ($au->getContentSize() + $contentSize >= $maxSize) {
                return false;
            }
            $data = $self->getData('AuParams', $au);
            if ($data === null) {
                return false;
            }
            if (!array_key_exists('ByTitle', $data) || $data['ByTitle'] !== true) {
                return false;
            }
            if (array_key_exists('expression', $data) && $data['expression'] === $expr) {
                return true;
            }
            return false;
        };

        // Refresh the contentProvider before trying to filter the list of AUs,
        $this->container->get('doctrine')->getManager()->refresh($contentProvider);

        // apply the filter to the list of AUs.
        $aus = $contentProvider->getAus()->filter($filter);

        // If there's one or more AUs in the list, use the first one. There shouldn't
        // ever be more than one.
        if($aus->count() >= 1) {
            $au = $aus->first();
        } else {
            // There was no AU for this content item. So create one.
            $au = new Aus();
            $au->setContentProvider($contentProvider);
            $au->setManaged(true);
            $au->setAuid('auid-type- ' . $expr);
            $au->setComment('Created by AusByTitle for ' . $expr);
            $au->setManifestUrl('http://pln.example.com/foo/bar');
            $this->container->get('doctrine')->getManager()->persist($au);
            // setData requires the AU be flushed to the database, because it
            // uses $au->getId().
            $this->container->get('doctrine')->getManager()->flush();

            // store the plugin data about this AU.
            $this->setData('AuParams', $au, array('ByTitle' => true, 'expression' => $expr));
        }

        // Create the content
        $contentBuilder = new ContentBuilder();
        $content = $contentBuilder->fromSimpleXML($contentXml);

        // add it to the deposit
        $content->setDeposit($deposit);

        // add it to the AU
        $content->setAu($au);

        // persist it.
        $this->container->get('doctrine')->getManager()->persist($content);
    }
```