# Please note
This guide is just being written. Everything is guaranteed to change.

# Overview

LOCKSS-O-Matic is an application that automates (to the extent possible) populating a Private LOCKSS Network (PLN) with content. It does this by providing 1) a set of web-based tools for PLN administrators and 2) an API for other applications to identify content for preservation.

In addition to providing tools to assist in getting content into a PLN, LOCKSS-O-Matic monitors the LOCKSS boxes in a network and also the status of content preserved in the network.

As described in the next section, LOCKSS-O-Matic doesn't create PLNs -- you need to do that yourself. However, once your PLN has been set up, you can start using LOCKSS-O-Matic to manage it.

## LOCKSS-O-Matic's relationship to LOCKSS

Each Private LOCKSS Network retrieves it configuration information, plugins, and Archival Unit definitions from a 'configuration server'. LOCSS-O-Matic acts as the configuration server for one or more PLNs. In addition, it serves the manifest pages for some Archival Units.

![LOCKSS-O-Matic overview](https://dl.dropboxusercontent.com/u/1015702/linked_to/LOMTopology.png)

The key difference between a conventional PLN and one that is managed by LOCKSS-O-Matic is in how new content is added to the PLN: the AU definition files (known as titles databases) and manifest pages in a conventional PLN are managed manually or with scripts that are specific to a particular PLN, whereas the AU definitions and manifest pages for a LOCKSS-O-Matic PLN are managed through a set of web-based tools.

## Types of content LOCKSS-O-Matic can manage

LOCKSS-O-Matic doesn't manage the content preserved in a PLN -- it manages the configuration files that a PLN uses to harvest content. The types of content that this 'management' will work for are:

* From 'content providers'
* Manually deposited content
* Content preserved in 'external' PLNs

### Deposits from content providers

Content produced by external applications (in LOCKSS-O-Matic jargon, 'content providers'). These application need to communicate with LOCKSS-O-Matic via the SWORD protocol to tell it about the content they want to preserve in one or more PLNs.

All LOCKSS-O-Matic needs to add content to a PLN is a list of URLs to the content. In effect, the URLs that a content provider deposits into LOCKSS-O-Matic will end up as the links in a LOCKSS manifest file. Once that happens, boxes in the PLN harvest it according to the rules defined in the LOCKSS plugin associated with that manifest as they would normally do.

There is one special type of content that LOCKSS-O-Matic treats specially: content that is packaged into compressed archive files such as ZIP, 7-Zip, and Compressed Tar. Ultimately, links to these files end up on normal LOCKSS manifest pages and are harvested into the PLN just like any other content. The 'special' treatment this type of content receives is nothing more than a set of tools that allows content providers to add the compressed archive files to the PLN.

### Manually deposited content

Content prepared for harvesting by a PLN outside of LOCKSS-O-Matic but registered with LOCKSS-O-Matic manually. Currently, this is done by uploading a delimited file containing the contents' URLs or by providing the URL of a LOCKSS manifest. URLs deposited in this way also end up on ordinary LOCKSS manifest pages that a PLN uses to harvest content from.

### Content preserved in external PLNs

Content that is maintained outside of LOCKSS-O-Matic. URLs to this content are not registered with LOCKSS-O-matic; instead, the title database files from a PLN are uploaded, and the boxes on the PLN are registered with LOCKSS-O-Matic. For this type of content, LOCKSS-O-Matic only provides monitoring services for the PLN's boxes and AUs.

# Installation

Instructions for installing LOCKSS-O-Matic are available [here](https://github.com/mjordan/lockss-o-matic/blob/master/INSTALL.md).

# Configuration

## Register a PLN (Private LOCKSS Network)

## Create content owners

Organizations, comprised of individual users.

## Create content providers

### Applications

### Manual deposits

# Network and content monitoring

# Getting content out of PLNs

# User management
Three roles: admins, depositors, and monitors.

Admins
* Add content owners
* Add users
* Add PLNs
* Add content providers
* Add deposits
* Access monitoring information, reports

Depositors
* Add deposits
* Access monitoring information, reports

Monitors
* Access monitoring information, reports

