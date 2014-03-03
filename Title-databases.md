# Overview
LOCKSS-O-Matic generates a PLN's title database files and writes them to a [location on its own filesystem](https://github.com/mjordan/lockss-o-matic/wiki/PLN-config-files) where the LOCKSS boxes can access them.

# Title sets
The titleSet XML is added to the top of each title database file.
```xml
<lockss-config>

 <property name="org.lockss.titleSet">
  <property name="Simon Fraser University">
   <property name="name" value="All Simon Fraser University AUs" />
   <property name="class" value="xpath" />
   <property name="xpath" value="[attributes/publisher='Simon Fraser University']" />
  </property>
 </property>
```

## AU configuration stanzas
All AU properties are stored in the [au_properties table](https://github.com/mjordan/lockss-o-matic/wiki/Database-schema) as key => value pairs: the XML attribute "name" is stored in au_properties.property_key and the XML attribute "value" is stored in au_properties.property_value.

```xml
<property name="org.lockss.title">

<!--
The outermost property of an AU stanza has no value so we will store a NULL in its
au_properties.property_value. We also use NULL for this property's au_properties.id.
-->
<property name="SFUCartoonsPluginSimonFraserUniversityLibraryEditorialCartoonsCollectionNorrisLen2001">

<!--
 Top-level properties (i.e., direct children of the element above) have a au_properties.parent_id equal
 to the au_properties.id of that property, and all other properties have a au_properties.parent_id equal
 to the au_properties.id of their direct ancestor.
-->
  <property name="attributes.publisher" value="Simon Fraser University"/>
  <property name="journalTitle" value="Simon Fraser University Library Editorial Cartoons Collection"/>
  <property name="title" value="Simon Fraser University Library Editorial Cartoons Collection: Norris, Len (2001) - Testing"/>
  <property name="plugin" value="ca.sfu.lib.plugin.cartoons.SFUCartoonsPlugin"/>

  <!-- Properties that are container elements in the XML have a au_properties.property_value" of NULL. -->
  <property name="param.1">
    <property name="key" value="base_url"/>
    <property name="value" value="http://edocs.lib.sfu.ca/projects/Cartoons/lockss/"/>
  </property>
  <property name="param.2">
    <property name="key" value="year"/>
    <property name="value" value="2001"/>
  </property>
  <property name="param.3">
    <property name="key" value="cartoonist"/>
    <property name="value" value="1"/>
  </property>
</property>

<!-- Other stanzas go here, one stanza per Archival Unit. -->
```
```xml
  </property>
</lockss-config>

```