LOCKSS-O-Matic provides a minimalist SWORD v2 server that allows external applications (called 'content providers') to deposit URLs pointing to content that is to be preserved in a PLN (Private LOCKSS Network).

In the examples below, LOCKSS-O-Matic is the server, and the [Archivematica](https://www.archivematica.org) Storage Service is the client. However, this SWORD implementation applies to all content providers, not just Archivematica. The example Archivematica instance is at http://archivematica.example.org and LOCKSS-O-Matic is at http://lockssomatic.example.org. The content file being managed by the SWORD deposit is an Archivematica AIP with the UUID dd3e3247-8466-4f2a-bb32-22a210cfce60. LOCKSS-O-Matic is managing a small Private LOCKSS Network containing two boxes, http://lockss1.example.org and http://lockss2.example.org.

# Workflow Overview

The workflow used in LOCKSS-O-Matic's SWORD implementation is as follows:

* Content provider packages content (typically compressed Zip, 7-Zip, or compressed Tar files) when it is ready to have it stored in a PLN and exposes it on the web for harvesting by the PLN
* Content provider POSTs the list of files (e.g., a zip, .7z, or .tgz file or parts of one created with a utility like ```split```) that make up the content to LOCKSS-O-Matic. This list is in the form of an Atom document.
* LOCKSS-O-Matic parses the list of files in the Atom document and registers them in its database.
* LOCKSS-O-Matic regenerates the configuration files of all the LOCKSS boxes in the PLN
* LOCKSS boxes harvest the content files from the content provider
* Content provider periodically polls LOCKSS-O-Matic (GETs the State document) to determine when the content has been harvested by the LOCKSS network and when polling agreement has been reached (i.e., when all boxes report 'agreement')
* If/when the content provider wants to remove its local copy of the content, it POSTs a metadata update to LOCKSS-O-Matic
* LOCKSS-O-Matic regenerates the relevant configuration files used by the LOCKSS boxes in the PLN so they will stop harvesting the content

Note that the content provider is not obliged to delete its local copy of the content. LOCKSS-O-Matic will only flag the content as 'down' (i.e., not to be reharvested by LOCKSS) if the content provider indicates it intends to delete its local copy.

# Service Document

Archivematica issues a GET (with an HTTP header of 'On-Behalf-Of' with the value of the Archivematica instance’s content provider UUID in the target LOM instance) to the SD-IRI (http://lockssomatic.example.org/api/sword/2.0/sd-iri). LOCKSS-O-Matic responds with a Service Document like:

```xml
<?xml version="1.0"?>
<service xmlns:dcterms="http://purl.org/dc/terms/" 
         xmlns:sword="http://purl.org/net/sword/" 
         xmlns:atom="http://www.w3.org/2005/Atom" 
         xmlns:lom="http://lockssomatic.info/SWORD2" 
         xmlns="http://www.w3.org/2007/app">
  <sword:version>2.0</sword:version>
  <!-- sword:maxUploadSize is the maximum file size in content element, measured in kB (1,000 bytes). -->
  <sword:maxUploadSize>10000</sword:maxUploadSize>
  <lom:uploadChecksumType>SHA-1 MD5</lom:uploadChecksumType>
  <workspace>
    <atom:title>LOCKSSOMatic</atom:title>
    <!-- The client creates a deposit by HTTP POSTing XML describing the deposit to this URL. -->
    <collection href="http://example.com/api/sword/2.0/col-iri/473A1B0D-425F-417B-94CF-28C3FC04B0E2">
      <!-- The content will find its way into an AU with this LOCKSS plugin. -->
      <lom:pluginIdentifier id="ca.sfu.test"/>
      <atom:title>Test provider</atom:title>
      <accept>application/atom+xml;type=entry</accept>
      <sword:mediation>true</sword:mediation>
      <!-- The deposit must specify these properties for each deposit. Other properties are OK -->
      <lom:property name="journalTitle"/>
      <lom:property name="base_url"/>
      <lom:property name="year"/>
    </collection>
  </workspace>
</service>
```

If the files that are to be preserved in the PLN exceed the value of <sword:maxUploadSize>, the content provider should split them into subfiles and post the URLs of each of the subfiles so they can be recombined when retrieved from the PLN. The Linux ```split``` and ```cat``` commands are suitable for these tasks:

```split -d -a3 bigfile.zip bigfile.zip.```

The ```-d -a3``` options create subfiles that have extensions following the pattern '001', '002', '003', etc. This option is useful if the subfiles are to be harvested by the [Generic Compressed Archive LOCKSS plugin](https://github.com/mjordan/lockss-o-matic/wiki/Generic-Compressed-Archive-Plugin) that ships with LOCKSS-O-Matic, and also allows easy recombining of the subfiles later:

```cat bigfile.zip.* > bigfile.zip```

# Creating a Resource with an Atom Entry

Archivematica issues a POST to the Col-IRI, ensuring that the <id> element in the Atom entry contains the UUID of the AIP, and that the URLs to the files to be preserved are listed in lom:content elements:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<entry xmlns="http://www.w3.org/2005/Atom" 
             xmlns:lom="http://lockssomatic.info/SWORD2">
    <title>Journal title goes here</title>
    <id>urn:uuid:e59d9233-f6ad-49db-af6e-5f5c601e6f99</id>
    <updated>2014-10-07T12:07:43-07:00</updated> <!-- ignored -->
    <author>
        <name>various</name> <!-- ignored -->
    </author>
    <summary type="text">Image samples from the internet</summary> 
    <!-- LOM uses this, but does not pass it on to LOCKSS -->
    <!-- @size is the file size in kB (1,000 bytes) -->
    <lom:content size="8922" checksumType="md5" checksumValue="ed5697c06b97f95e1221f857a3c08661">
      http://example.com/1/1995/cartoon.png
        <!-- properties required by the LOCKSS plugin for the provider -->
        <lom:property name="base_url" value="http://example.com"/>
        <lom:property name="year" value="1995"/>
        <lom:property name="journalTitle" value="Some silly journal title" />
        

        <!-- other properties passed along to LOCKSS -->
        <lom:property name="cartoonist" value="1"/>
        <lom:property name="attributes.publisher" value="Publishing Co." />
        <lom:property name="issn" value="1234-1234" />
        <lom:property name="eissn" value="1234-1234" />
    </lom:content>

    <lom:content size="1798" checksumType="md5" checksumValue="ff9a208611f892d147ef0f213150323e">
      http://example.com/1/1996/path/to/editorial.jpg
        <lom:property name="base_url" value="http://example.com"/>
        <lom:property name="year" value="1996"/>
        <lom:property name="journalTitle" value="Some silly journal title" />
        
        <lom:property name="attributes.publisher" value="Publishing Co." />
        <lom:property name="cartoonist" value="1"/>
        <lom:property name="issn" value="1234-1234" />
        <lom:property name="eissn" value="1234-1234" />
    </lom:content>

    <lom:content size="1923" checksumType="md5" checksumValue="5619bbabea01c0841cd99c6cf4ad3b33">
      http://example.com/4/1995/different/path/funny.jpg
        <lom:property name="base_url" value="http://example.com"/>
        <lom:property name="year" value="1995"/>
        <lom:property name="journalTitle" value="Some silly journal title" />
        
        <lom:property name="cartoonist" value="4"/>
        <lom:property name="attributes.publisher" value="Publishing Co." />
        <lom:property name="issn" value="1234-1234" />
        <lom:property name="eissn" value="1234-1234" />
    </lom:content>
</entry>
```

LOCKSS-O-Matic responds with a 201 Created and the Location header with the entry’s Edit-IRI, and the deposit receipt.

# Deposit Receipt
Contains the Cont-IRI, the EM-IRI, and the State-IRI.

```xml
<entry xmlns="http://www.w3.org/2005/Atom" xmlns:sword="http://purl.org/net/sword/">
    <sword:treatment>Stored in LOCKSS via LOCKSS-o-matic</sword:treatment>
    <content type="application/zip" src="http://lockssomatic.example.org/api/sword/2.0/cont-iri/12/dd3e3247-8466-4f2a-bb32-22a210cfce60" />

    <!-- EM-IRI. The EM-IRI and Cont-IRI can (and in LOCKSS-O-Matic, will) have the same value.-->
    <link rel="edit-media" href="http://lockssomatic.example.org/api/sword/2.0/cont-iri/12/dd3e3247-8466-4f2a-bb32-22a210cfce60" />

    <!-- SE-IRI (can be same as Edit-IRI) -->
    <!-- Archivematica will POST to this iri when deleting local content -->
    <link rel="http://purl.org/net/sword/terms/add" href="http://lockssomatic.example.org/api/sword/2.0/cont-iri/12/dd3e3247-8466-4f2a-bb32-22a210cfce60/edit" />
    <!-- Edit-IRI -->
    <link rel="edit" href="http://lockssomatic.example.org/api/sword/2.0/cont-iri/12/dd3e3247-8466-4f2a-bb32-22a210cfce60/edit" />
    <!-- In LOCKSS-O-Matic, the State-IRI will be the EM-IRI/Cont-IRI with the string ‘/state’ appended. -->
    <link rel="http://purl.org/net/sword/terms/statement" type="application/atom+xml;type=feed" 
      href="http://lockssomatic.example.org/api/sword/2.0/cont-IRI/12/dd3e3247-8466-4f2a-bb32-22a210cfce60/state" />
</entry>
```

# SWORD Statement

State-IRI is defined in the deposit receipt. GET requests to the State-IRI for a resource will return an Atom feed as described below.

The following state terms and message values are allowed, using the namespace http://lockssomatic.info/SWORD2:

Term | Message (one of)
--- | ---
failed | Content cannot be harvested by LOCKSS.
disagreement | LOCKSS network is not in agreement on content checksums.
agreement | LOCKSS network agrees internally on content checksums.

These values appear in the 'state' attribute of the <lom:server> element. If the 'state' attributes of all <lom:server> elements within the same <lom:content> node have a value of 'agreement', the content provider may delete from local storage the file identified by the <lom:content> element.

Sample SWORD statement serialized as an Atom feed:

```xml
<atom:feed xmlns:sword="http://purl.org/net/sword/terms/" xmlns:atom="http://www.w3.org/2005/Atom" xmlns:lom="http://lockssomatic.info/SWORD2">
  <atom:entry>
    <atom:category scheme="http://purl.org/net/sword/terms/" term="http://purl.org/net/sword/terms/originalDeposit" label="Orignal Deposit"/>

    <!-- This lom:content node describes a single .7z file. -->
    <lom:content id="http://archivematica.example.org/archival-storage/download/aip/dd3e3247-8466-4f2a-bb32-22a210cfce60.7z">
      <lom:serverlist>
        <lom:server id="1" state="agreement" src="http://lockss1.example.org:8083/ServeContent?url=http://archivematicastorage.example.com/lockssomatic/dd3e3247-8466-4f2a-bb32-22a210cfce60.7z" checksumType="md5" checksumValue="bd4a9b642562547754086de2dab26b7d" />
        <lom:server id="2" state="failed" src="http://lockss2.example.org:8083/ServeContent?url=http://archivematicastorage.example.com/lockssomatic/dd3e3247-8466-4f2a-bb32-22a210cfce60.7z" checksumType="md5" checksumValue="bd4a9b642562547754086de2dab26b7d" />
      </lom:serverlist>
    </lom:content>

    <!-- This and the next lom:content nodes describe the same file split into two parts as described under
       'Service Document', above). -->
    <lom:content id="http://archivematica.example.org/archival-storage/download/aip/dd3e3247-8466-4f2a-bb32-22a210cfce60.7z.001">
      <lom:serverlist>
        <lom:server id="1" state="agreement" src="http://lockss1.example.org:8083/ServeContent?url=http://archivematicastorage.example.com/lockssomatic/dd3e3247-8466-4f2a-bb32-22a210cfce60.7z.001" checksumType="md5" checksumValue="10a60edc657009001825f270d1fbfc46" />
        <lom:server id="2" state="failed" src="http://lockss2.example.org:8083/ServeContent?url=http://archivematicastorage.example.com/lockssomatic/dd3e3247-8466-4f2a-bb32-22a210cfce60.7z.001" checksumType="md5" checksumValue="10a60edc657009001825f270d1fbfc46" />
      </lom:serverlist>
    </lom:content>
    <lom:content id="http://archivematica.example.org/archival-storage/download/aip/dd3e3247-8466-4f2a-bb32-22a210cfce60.7z.002">
      <lom:serverlist>
        <lom:server id="1" state="agreement" src="http://lockss1.example.org:8083/ServeContent?url=http://archivematicastorage.example.com/lockssomatic/dd3e3247-8466-4f2a-bb32-22a210cfce602.7z.002" checksumType="md5" checksumValue="226190d94b21d1b0c7b1a42d855e419d" />
        <lom:server id="2" state="disagreement" src="http://lockss2.example.org:8083/ServeContent?url=http://archivematicastorage.example.com/lockssomatic/dd3e3247-8466-4f2a-bb32-22a210cfce602.7z.002" checksumType="md5" checksumValue="41723c487ed7cef4827ba837e7125d08" />
       </lom:serverlist>
    </lom:content>

  </atom:entry>
</atom:feed>
```

# Updating Metadata

The content provider informs LOCKSS-O-Matic that it wants to delete the local copy of a file by PUTing to the SE-IRI an Atom document containing lom:content elements with a recrawl="false" attribute for each file. LOCKSS-O-Matic responds with a 202 Accepted and updates the LOCKSS configuration files to indicate that the AU the file is in should not be reharvested. After the configuration files have been updated, LOCKSS-O-Matic will respond with a 200 OK to the same request.

```xml
<?xml version="1.0"?>
<entry xmlns="http://www.w3.org/2005/Atom" xmlns:dcterms="http://purl.org/dc/terms/" xmlns:lom="http://lockssomatic.info/SWORD2">
    <id>urn:uuid:dd3e3247-8466-4f2a-bb32-22a210cfce60</id>
    <lom:content recrawl="false">http://archivematica.example.org/archival-storage/download/aip/dd3e3247-8466-4f2a-bb32-
+22a210cfce60.001</lom:content>
    <lom:content recrawl="false">http://archivematica.example.org/archival-storage/download/aip/dd3e3247-8466-4f2a-bb32-22a210cfce60.002</lom:content>
</entry>
```

LOCKSS-O-Matic can return the following HTTP response codes:

* HTTP 202 (Accepted) meaning LOM is updating the LOCKSS config files saying not to harvest this, but it is not done yet.
* HTTP 200 (OK) meaning all config updates are complete
* HTTP 204 (No Content) if there is no matching AIP
* HTTP 409 (Conflict) meaning there are files in the LOCKSS Archival Unit (AU) that do not have ‘recrawl=false’.

# Acknowledgements

Based on https://www.archivematica.org/mediawiki/index.php?title=LOCKSS_Integration

![PKP PLN Overview](https://i.creativecommons.org/l/by-sa/3.0/88x31.png)