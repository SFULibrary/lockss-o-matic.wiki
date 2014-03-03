# Overview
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
        <key>au_manifest</key>
        <displayName>Manifest page</displayName>
        <description>The fully qualified path to the manifest page.</description>
        <type>3</type>
        <size>100</size>
        <definitional>true</definitional>
        <defaultOnly>false</defaultOnly>
      </org.lockss.daemon.ConfigParamDescr>
    </list>
  </entry>
  <entry>
    <string>au_name</string>
    <string>&quot;Generic Compressed Archive %s&quot;, base_url</string>
  </entry>
  <entry>
    <string>au_start_url</string>
    <string>&quot;%s&quot;, base_url</string>
  </entry>
  <entry>
    <string>au_def_pause_time</string>
    <long>6000</long>
  </entry>
  <entry>
    <string>au_def_new_content_crawl</string>
    <long>1209600000</long>
  </entry>
  <entry>
    <string>plugin_notes</string>
    <string>Plugin for use with PLN managed by LOCKSS-O-Matic. Only harvests compressed archive files, e.g., .zip, .7z, .tgz, etc.</string>
  </entry>
  <entry>
    <string>plugin_name</string>
    <string>LOCKSS-O-Matic Generic Compressed Archive Plugin</string>
  </entry>
  <entry>
    <string>plugin_identifier</string>
    <string>info.lockssomatic.GenericCompressedArchivePlugin</string>
  </entry>
  <entry>
    <string>au_crawlrules</string>
    <list>
      <string>1,&quot;%s.*(\.zip|\.7z|\.tgz)&quot;, base_url</string>
      <string>1,&quot;^%s&quot;, base_url</string>
      <string>1,&quot;%s&quot;, au_manifest</string>
    </list>
  </entry>
</map>
```