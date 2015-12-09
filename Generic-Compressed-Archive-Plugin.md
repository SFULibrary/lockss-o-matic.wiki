# Overview

LOCKSS-O-Matic includes a LOCKSS plugin that harvests compressed archive files (specifically, .zip. .7z., and .tgz archives) that are accessible from content providers. It defines three properties that are generated automatically by LOCKSS-O-Matic, "base_url", "manifest_url", and "permission_url", and added to the AU configuration stanza along with the other AU-specific properties.

The list of URL patterns that this plugin harvests is intentionally small. LOCKSS-O-Matic assumes that most content that will be produced by content providers will be serialized into compressed archives in these formats.

LOCKSS-O-Matic will work with any LOCKSS plugin as long as it allows AU manifest pages to be served by the LOCKSS-O-Matic application. LOCKSS-O-Matic provides the Generic Compressed Archive Plugin as a way to allow content providers that can expose ZIP, 7-Zip, and Compressed Tar Archives to be harvested without writing custom plugins.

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
    <string>Plugin for use with PLNs managed by LOCKSS-O-Matic. Harvests compressed archive files, e.g., .zip, .7z, and .tgz and files with extensions .001, .002, .003, etc.</string>
  </entry>
  <entry>
    <string>plugin_identifier</string>
    <string>info.lockssomatic.plugin.GenericCompressedArchivePlugin</string>
  </entry>
  <entry>
    <string>plugin_version</string>
    <string>1</string>
  </entry>
  <entry>
    <string>au_crawlrules</string>
    <list>
      <string>1,"^%s.*\.(zip|7z|tgz|\d\d\d)$", base_url</string>
    </list>
  </entry>
</map>
```

# Permission statement

```html
<html>
<title>edocs.lib.sfu.ca LOCKSS Permission statement</title>
<body>
  <img src="http://www.lockss.org/images/LOCKSS-small.gif" height="108" width="108">
LOCKSS system has permission to collect, preserve, and serve this Archival Unit
</body>
</html>
```

# Manifest page

```html
<html>
  <title>Simon Fraser University Library Test Manifest Page</title>
  <body>
  <h1>Simon Fraser University Library Test Manifest Page</h1>
  <ul>
    <li><a href="http://edocs.lib.sfu.ca/lockssplugintests4/test.7z">7z</a></li>
    <li><a href="http://edocs.lib.sfu.ca/lockssplugintests4/test.tgz">tgz</a></li>
    <li><a href="http://edocs.lib.sfu.ca/lockssplugintests4/test.zip">zip</a></li>
  </ul>
  <img src="http://www.lockss.org/images/LOCKSS-small.gif" height="108" width="108">
LOCKSS system has permission to collect, preserve, and serve this Archival Unit
</html>
```

# Title database AU configuration stanza

```xml
<property name="LOMContentProvider23AU462">
   <property name="attributes.publisher" value="Acme University Library" />
   <property name="journalTitle" value="Acme University Library Archivematica Content Provider" />
   <property name="title" value="Acme University Library Archivematica Content Provider, AU 462" />
   <property name="plugin" value="info.lockssomatic.plugin.GenericCompressedArchivePlugin" />
   <property name="param.1">
    <property name="key" value="base_url" />
    <property name="value" value="http://edocs.lib.sfu.ca/lockssplugintests4/" />
   </property>
   <property name="param.2">
    <property name="key" value="manifest_url" />
    <property name="value" value="http://lib-general.lib.sfu.ca/lockssomatic_tests/manifest4.htm" />
   </property>
   <property name="param.3">
    <property name="key" value="permission_url" />
    <property name="value" value="http://edocs.lib.sfu.ca/projects/Cartoons/LOCKSSPermission.htm" />
   </property>
 </property>
```