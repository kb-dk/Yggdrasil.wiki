The following describe the protocol for preservation messages between Valhal and Yggdrasil, including the transfer of metadata.

The metadata must be included directly in the preservation message. Since the content for a metadata entity currently only occupies a few kb, and given the fact that RabbitMQ with ease can handle messages of 100MB+ size, it is much faster and easier to send the metadata inside the preservation message.

### Security
Regarding the safety for the content of the messages, we have the same approach as for the file transfer: we start using a firewall that is configured to allow communication on the ports of RabbitMQ.
If there is a need for additional security, one can consider using certificates and SSL connections, see [http://www.rabbitmq.com/ssl.html](http://www.rabbitmq.com/ssl.html)

### Message content
Beside metadata the message must contain some general information about the given element to be preserved; for example it’s UUID, preservation profile, model type, ID on Valhal, and possibly some values of a content file. The message must be packed in JSON with the following entries:

* UUID - unique identifier of the element that must be preserved.
* Preservation_profile - the preservation profile under which the element must be preserved. This must match the bitrepository collection, in which the element is going to be preserved in. 
* Valhal_ID - ID of the element on Valhal. This is to be used in connection with the PreservationResponse messages.
* Model - What type of model to be preserved. This is used to find the related metadata transformation script.
* File_UUID [OPTIONAL] - unique identifier for the content file to be downloaded and preserved.
* Content_URI [OPTIONAL] – The URL from where the content file can download. 
* metadata - Contains all metadata packed in XML. All the relevant fedora datastreams are inserted directly using their XML format.

Instance example:

File example:
