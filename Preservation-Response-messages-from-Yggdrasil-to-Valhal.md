When Yggdrasil has received a preservation task via a preservation message from Valhal, it must be possible for Yggdrasil to continuously report back the state of this preservation task and new preservation metadata to Valhal.

The preservation state and metadata on Valhal is updated via messages over RabbitMQ from Yggdrasil, PreservationResponseMessage.

These messages are in the JSON format, and they contain the metadata to be updated and the information needed to identify which element that should have its metadata updated.

The message must be sent over the common message queue for Yggdrasil and Valhal therefore a new queue for PreservationResponseMessages should be defined in the message queue configuration. The queue is under the heading 'preservation -> response' in the configuration, 'mq_config.yml'.

There must be the same security for these preservation messages as for the messages sent from Valhalla to Yggdrasil.

### Message content
The preservation message must include parameters for the metadata fields and their corresponding values. The JSON format is like this:

    {
     "id": "valhal:id",
     "model": "valhal:Model",
     "preservation":{
                     "preservation_state":"A valid preservation state from the list.",
                     "preservation_details":"Details for the preservation state.",
                     "warc_id":"The id of the WARC file, where the metadata element is stored.",
                     "file_warc_id":"The id of the WARC file, where the filecontent of a ContentFile is stored."
                    }
     "update":{
               "uuid":"The id of the WARC-update-record",
               "warc_id":"The id of the WARC-file containing the preservation update record",
               "file_uuid":"The id of the WARC-update-record",
               "file_warc_id":"The id of the WARC-file containing the preservation update record",
               "time":"The date for the updated preservation"
              }
    }

It is required that both the values of 'id' and 'model' are set, and that the element 'preservation' is available. However, it isn’t a requirement that all the metadata fields in 'preservation' are set, e.g. the warc_id field should only be set, when the data has been packaged in a WARC file.
Also, it should be noted, that only for ContentFile is the 'file_warc_id' field used, since it refers to the place, where the fileContent of the ContentFile is stored, as opposed to the 'warc_id', which is where the metadata object for the ContentFile is stored.

The values of the fields 'id' and 'model' are known by Yggdrasil, as they are contained in the preservation message originally send from Valhal.

### Preservation states
All three fields under 'preservation' are text strings, but only the value of the metadata field 'preservation_state', is expected. The following are valid values for 'preservation_state':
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

### Update preservation

The 'update' element is only used when dealing with preservation updates. 
By preservation update is meant updating some element, which has previously been preserved, and after some modification (e.g. added/fixed descriptive metadata, improved technical / characterization metadata) it is being preserved again in an updated version.

An updated preservation is needed, since the original preserved version cannot be modified after it has been placed under preservation. 
The original preservation version is identified through the 'UUID' (or 'FILE_UUID'), which is used as id for the WARC-record. The updated preservation version cannot use the same WARC-record-id, but instead it creates a new one, and refers back to the original preservation version through the same UUID (or 'FILE_UUID'). This new id is returned in the update-element along with the id of the WARC-file containing this updated version (either as the fields 'uuid' and 'warc_id' or 'file_uuid' and 'file_warc_id', depending on whether it is the metadata element or the file content element, which is being updated).

