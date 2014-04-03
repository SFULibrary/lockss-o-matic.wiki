LOCKSS-O-Matic provides a simple SWORD server that allows external applications (called 'content providers') to deposit URLs pointing to content that is to be preserved in a Private LOCKSS Network.

# Workflow

* Digital content is processed and packaged into packages (typically serialized in .zip, .7z, or .tgz files)
* Content provider sends the final AIP to the Storage Service using the 'Store AIP' micro-service
* Storage Service keeps a local copy of the AIP
* Storage Service POSTs the list of files (e.g., a .7z file or parts of one created with split) that make up the AIP to LOCKSS-O-Matic. This list is in the form of an Atom document.
* LOCKSS-O-Matic parses the list of files in the Atom document and registers them in its database.
* LOCKSS-O-Matic edits the configuration files of all the LOCKSS boxes in the Private LOCKSS Network
* LOCKSS boxes harvest the AIP files from the Storage Service
* Storage Service polls LOCKSS-O-Matic (GETs the State document) to determine when the AIP has been stored in LOCKSS
* If/When the Storage Service wants to remove its local copy of the AIP, it first POSTs a metadata update to LOCKSS-O-Matic
* LOCKSS-O-Matic then updates the configuration files in LOCKSS boxes so they will stop harvesting the AIP

# Acknowledgement

Based on https://www.archivematica.org/mediawiki/index.php?title=LOCKSS_Integration
![PKP PLN Overview](https://i.creativecommons.org/l/by-sa/3.0/88x31.png)