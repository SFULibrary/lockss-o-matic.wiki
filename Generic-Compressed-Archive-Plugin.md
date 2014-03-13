# Overview

LOCKSS-O-Matic includes a LOCKSS plugin that harvests compressed archive files (specifically, .zip. .7z., and .tgz archives) that are accessible from content providers. It defines two properties that are generated automatically by LOCKSS-O-Matic, "base_url" and "au_manifest" and added to the AU configuration stanza along with the other AU-specific properties.

The list of URL patterns that this plugin harvests is intentionally small. LOCKSS-O-Matic assumes that most content that will be produced by content providers will be serialized into compressed archives in these formats.

LOCKSS-O-Matic will work with any LOCKSS plugin as long as it allows AU manifest pages to be served by the LOCKSS-O-Matic application. LOCKSS-O-Matic provides the Generic Compressed Archive Plugin as way to allow content providers that can expose ZIP, 7-Zip, and Compressed Tar Archives to be harvested without writing custom plugins.

# Plugin XML

```xml
<map>
  <entry>
    <string>plugin_config_props</string>
    <list>
      <org.lockss.daemon.ConfigParamDescr>
        <key>base_url</key>
        <displayName>Base URL</displayName>
        <description>The fullly qualified path to where the files to harvest are sitting.</description>
        <type>3</type>
        <size>100</size>
        <definitional>true</definitional>
        <defaultOnly>false</defaultOnly>
      </org.lockss.daemon.ConfigParamDescr>
      <org.lockss.daemon.ConfigParamDescr>
        <key>manifest_url</key>
        <displayName>Manifest page</displayName>
        <description>The fully qualified path to the manifest page.</description>
        <type>3</type>
        <size>100</size>
        <definitional>true</definitional>
        <defaultOnly>false</defaultOnly>
      </org.lockss.daemon.ConfigParamDescr>
      <org.lockss.daemon.ConfigParamDescr>
        <key>permission_url</key>
        <displayName>LOCKSS permission statement URL</displayName>
        <description>URL to the LOCKSS permission statement on the server hosting the content to be harvested.</description>
        <type>3</type>
        <size>100</size>
        <definitional>true</definitional>
        <defaultOnly>false</defaultOnly>
      </org.lockss.daemon.ConfigParamDescr>
    </list>
  </entry>
  <entry>
    <string>au_name</string>
    <string>"LOM Generic Compressed Archive %s", base_url</string>
  </entry>

  <entry>
    <string>au_start_url</string>
    <list>
      <string>"%s", manifest_url</string>
      <string>"%s", permission_url</string>
    </list>
  </entry>

  <entry>
    <string>au_def_new_content_crawl</string>
    <long>1209600000</long>
  </entry>
  <entry>
    <string>au_def_pause_time</string>
    <long>6000</long>
  </entry>
  <entry>
    <string>plugin_name</string>
    <string>LOCKSS-O-Matic Generic Compressed Archive Plugin</string>
  </entry>
  <entry>
    <string>plugin_notes</string>
    <string>Plugin for use with PLNs managed by LOCKSS-O-Matic. Only harvests compressed archive files, e.g., .zip, .7z, and .tgz.</string>
  </entry>
  <entry>
    <string>plugin_identifier</string>
    <string>info.lockssomatic.plugin.GenericCompressedArchivePlugin</string>
  </entry>
  <entry>
    <string>au_crawlrules</string>
    <list>
      <string>1,"^%s.*\.(zip|7z|tgz)$", base_url</string>
    </list>
  </entry>
</map>

```

An AU configuration stanza using this plugin would look like:

```xml
<property name="LOMContentProvider23AU462">
   <property name="attributes.publisher" value="Acme University Library" />
   <property name="journalTitle" value="Acme University Library Archivematica Content Provider" />
   <property name="title" value="Acme University Library Archivematica Content Provider, AU 462" />
   <property name="plugin" value="info.lockssomatic.GenericCompressedArchivePlugin" />
   <property name="param.1">
    <property name="key" value="base_url" />
    <property name="value" value="http://archivematica-storage.acme.ca/storage/" />
   </property>
   <property name="param.2">
    <property name="key" value="au_manifest" />
    <property name="value" value="http://lockssomatic.example.ca/plnconfigs/pln1/manifests/au_462.htm" />
   </property>
 </property>
```
The manifest at ```http://lockssomatic.example.ca/plnconfigs/pln1/manifests/au_462.htm``` lists the fully qualifed URLs to all of the zip files in the AU.