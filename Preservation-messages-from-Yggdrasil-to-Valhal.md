When Yggdrasil has received a preservation task via a preservation message from Valhal, it must be possible to continuously report back to Valhal the state of this preservation task.

The update of preservation metadata on Valhal must take place via messages over RabbitMQ from Yggdrasil, PreservationResponseMessage.

These messages are in the JSON format, and they contain the metadata to be updated and the information needed to identify which entity that should have its metadata updated.

The message must be sent over the common message queue for Yggdrasil and Valhal in the same way as it is done for the preservation messages from Valhal to Yggdrasil. However, the same queue may not be used, and therefore a new queue for PreservationResponseMessages should be defined in the MQ configuration. The queue is under the heading 'preservation:response' in the configuration.

There must be the same security for these preservation messages as for the messages sent from Valhalla to Yggdrasil.

### Message content
The preservation message must contain the parameters for which metadata fields which should be updated and their corresponding values. The JSON format is like this:

    {
     "id": "valhal:id",
     "model": "valhal:Model",
     "preservation":{
                     "preservation_state":"A valid preservation from the list.",
                     "preservation_details":"Details for the preservation state.",
                     "warc_id":"The id of the WARC file, where the data is stored."
                    }
    }

It is a requirement that both the values of 'id' and 'model' are set with their respective values, and that the felt 'preservation' is available. However, it isn’t a requirement that all the metadata fields in the 'preservation' should be a message. For example, it should be possible to only update the 'warc_id' or to update 'preservation_state' and 'preservation_details'.

Yggdrasil know the values of the fields 'id' and 'model', as it is contained in the preservation message that Yggdrasil use to make that response message from.

All the three fields under 'preservation' are text strings, and it's only the metadata field 'preservation_state', for which a value is expected. The following are valid values for 'preservation_state':
* PRESERVATION_REQUEST_RECEIVED
* PRESERVATION_REQUEST_RECEIVED_BUT_INCOMPLETE
* PRESERVATION_METADATA_DOWNLOAD_SUCCESS
* PRESERVATION_METADATA_DOWNLOAD_FAILURE
* PRESERVATION_METADATA_PACKAGED_SUCCESSFULLY
* PRESERVATION_METADATA_PACKAGED_FAILURE
* PRESERVATION_RESOURCES_DOWNLOAD_SUCCESS
* PRESERVATION_RESOURCES_DOWNLOAD_FAILURE
* PRESERVATION_PACKAGE_COMPLETE
* PRESERVATION_PACKAGE_WAITING_FOR_MORE_DATA
* PRESERVATION_PACKAGE_UPLOAD_INITIATED
* PRESERVATION_PACKAGE_UPLOAD_FAILURE
* PRESERVATION_PACKAGE_UPLOAD_SUCCESS
* PRESERVATION_REQUEST_FAILED

