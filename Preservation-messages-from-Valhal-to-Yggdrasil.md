The following describe the protocol for preservation messages between Valhal and Yggdrasil, including the transfer of metadata.

The metadata must be included directly in the preservation message. Since the content for a metadata entity currently only occupies a few KB, and given the fact that RabbitMQ easily can handle messages of 100MB+ size, it is much faster and easier to include the metadata in the preservation message.

### Security
As standard the security is handled using a firewall allowing communication on the ports of RabbitMQ. For higher security the use of certificates and SSL connections, see [http://www.rabbitmq.com/ssl.html](http://www.rabbitmq.com/ssl.html) can be considered.

### Message content
In addition to metadata the message must contain some general information about the given element to be preserved; for example it’s UUID, preservation profile, model type, ID on Valhal, and possibly some values of a content file. The message must be packed in JSON with the following entries:

* UUID - Unique identifier of the element that must be preserved.
* Preservation_profile - Defines how the element is perserved in the bitrepository. This must match the bitrepository collection, in which the element is going to be preserved. 
* Valhal_ID - ID of the element on Valhal. This is to be used in connection with the PreservationResponse messages. In the latest version, this corresponds with the UUID, and we are considering to remove it.
* Model - The Valhal model to be preserved. This is used to find the related metadata transformation script.
* File_UUID [OPTIONAL] - Unique identifier for the content file to be downloaded and preserved.
* Content_URI [OPTIONAL] – The URL from where the content file can be downloaded. 
* metadata - Contains all metadata packed in XML. The relevant fedora datastreams in XML are inserted directly, and descriptive metadata in RDF are transformed into MODS-XML before inserting.
* warc_id [OPTIONAL] - Only for preservation updates. The ID of the warc-file, where it originally has been preserved. It is used explicitly to tell Yggdrasil to make an preservation update for this element.

Instance example:

File example:
