## Importing data 

Data is currently preserved from Valhal through Yggdrasil into the Bitrepository. 
From Chronos perspective, it is done through a communication protocol between Valhal and Yggdrasil.

Importing data from the preservation will use a similar communication protocol, where Valhal requests Yggdrasil to retrieve preserved data.
This communication is split into two parts; request and responses.
Valhal makes one request to Yggdrasil, which then tries to handle the request and makes responses accordingly.

For Yggdrasil to handle the request, it must extract the data from the Bitrepository, and deliveres it to a given URL for Valhal.
This extraction and delivery can be split into several phases, where Yggdrasil sends responses to Valhal about the progress on retrieving the data.


### Security

There has to be some security for importing the data, to ensure that no bad data is imported (either by mistake or deliberately).
The security issues can be split into two aspects; data validation and operation authorization.

For validating the data a checksum can be used. This validation can be performed on Valhal and/or on Yggdrasil.
Yggdrasil is able to validate the checksum of the extracted record against the checksum in the WARC-record header, or against a checksum delivered in the request message.
Valhal can validate the received import file against the previously calculated checksum. But it cannot perform a checksum validation against all types of data, since Valhal only has the checksum of the file in ContentFiles, not the checksum of the packaged metadata or any other objects. Also, it does not have the checksum, if there have been made preservation updates of the ContentFile, and an older preserved version is requested to be imported.

The authorization of the import operation can prevent issues like 'man-in-the-middle' attacks, where the data on Valhal can be corrupted by someone with bad intentions.
One way of authorizing the operation is to place a validation of some extra input argument when trying to deliver the data, e.g. the controller requiring a token argument for performing the data import.
Also, this token should only be able to be used once, it should have a timeout, and no object should have more than one valid token at the time. Thus when the import is initiated; the token and timeout is created, and when the import is finished, the token is removed again.

Another aspect of authorization is who can initiate the import operation on Valhal. It would seem wrong to allow all users to initiate the import, so it should be restricted to those Valhal-users, who have administration or curator rights.


## PreservationImportRequest 

The request sent from Valhal to Yggdrasil for importing a given preserved record.


### PreservationImportRequest JSON format definition

    {
      type: $METADATA_OR_FILE
      uuid: $UUID
      preservation_profile: $BITREPOSITORY_COLLECTION
      url: $URL_FOR_DELIVERING_THE_DATA
      warc:
        warc_file_id: $NAME_OF_WARC_FILE
        warc_record_id: $ID_OF_WARC_RECORD
        warc_offset: $RECORD_OFFSET_IN_WARC_FILE (optional)
        warc_record_size: $SIZE_OF_WARC_RECORD (optional)
      security:
        checksum: $CHECKSUM_OF_DATA_TO_IMPORT (optional)
        token: $REQUIREMENT_FOR_ALLOWING_DATA_TO_BE_IMPORTED (optional)
        token_timeout: $LATEST_DATE_FOR_TOKEN_TO_BE_ACCEPTED (optional)
    }

### Message content

* type: 

    It must be possible to distinguish between different kinds of data, whether it is actual file content or it is the metadata representations. 
    This is done in the 'type' field, where it is either 'METADATA' or 'FILE'.

* uuid: 

    It is primarily used for the responses, where Valhal can use it to identify which object is having its data imported.
    It might also be used in the import of data as some of the extra security metadata.

* preservation_profile: 
    
    It tells where the data has been preserved, and is thus required for knowing where to extract the warc-file.

* url:

    The URL for where Yggdrasil must deliver the data, when it has been retrieved from the Bitrepository.

* warc:

    * warc_file_id:

        The id of the warc file, where the data has been packaged before it was sent to preservation.

    * warc_record_id:

        The id of the record within the WARC file.
        This ID will likely be identical to the uuid, since all initial preservations will be packaged in a warc-record with same ID as the uuid.
        But since it is possible to have updated preservation (and thus having several preserved records of the same object), it must be possible to distinguish between the different versions, and thus importing a updated preservation record instead of the initial preservation record.
        Valhal keeps track of these "preservation updates" and which warc-record and warc-file they have been packaged.

    * warc_offset: (optional)

        The offset of the warc record, thus how many bytes of data into the WARC-file begins the WARC-record, which we want to import.
        The field is optional since it might not be known what the offset is.

    * warc_record_size: (optional)

        The size of the warc-record. 
        Combining the warc_offset and the warc_record_size we can determine exactly which part of the warc-record, which we want to extract from the bitrepository, and thus only importing that exact data instead of the whole WARC-file.
        Like warc_offset, the field is optional since it is not necessary known.

* security:
    * checksum: 

        The checksum for validating the data. It must be in the format: “algorithm:checksum”, e.g. “sha-1:4c24916aa6280f784c40c28b53df9343f2efcecc”
        If this field has been set, then it will also validate with the warc-header- field WARC-Block-Digest, which contains checksum and algorithm in the same format as described above.
    
    * token: 

        The token to be used for authorizing when delivering the data.
    
    * token_timeout: 

        The timeout date for the token. It should not be possible to use the token, when this date has been reached.

### Example for the file of a ContentFile:

    {
      type: FILE
      uuid: uuid-1234
      preservation_profile: eternity
      url: http://valhal.kb.dk:3000/import_file/
      warc:
        warc_file_id: example.warc
        warc_record_id: uuid-1234-warc-record
        warc_offset: 87539319
        warc_record_size: 1729
      security:
        checksum: d41d8cd98f00b204e9800998ecf8427e
        token: THIS_IS_A_TOKEN
        token_timeout: Tue Aug 11 12:29:46 CEST 2015
    }

## PreservationImportResponse 

The responses sent from Yggdrasil to Valhal for importing a given preserved record.


### PreservationImportResponse JSON format definition

    {
      type: $METADATA_OR_FILE
      uuid: $UUID
      response: 
        state: $STATE
        detail: $DETAIL_FOR_STATE
        date: $TIMESTAMP_FOR_STATE
    }


### Message content

* type:

    Like in the ImportRequest, either 'METADATA' or 'FILE'.

* uuid:

    Like in the ImportRequest, the UUID of the object to have data imported.

* Response:
    * state:

        The new state for the import of the data requested, as described in the following section.

    * detail: (optional)

        A description about why the state has been changed. It is important for failures, but can be ignored for the other states.

    * date:

        The timestamp for when the import has changed to this state.


### List of import states
The following states
* PRESERVATION_IMPORT_REQUEST_RECEIVED_AND_VALIDATED

    When Yggdrasil has received and validated the ImportRequest.

* PRESERVATION_IMPORT_REQUEST_VALIDATION_FAILURE

    If anything is invalid or missing from the ImportRequest.

* PRESERVATION_IMPORT_RETRIEVAL_FROM_BITREPOSITORY_INITIATED

    When Yggdrasil starts to retrieve the data from the Bitrepository

* PRESERVATION_IMPORT_RETRIEVAL_FROM_BITREPOSITORY_FAILURE

    If Yggdrasil fails to retrieve the data from the Bitrepository

* PRESERVATION_IMPORT_DELIVERY_INITIATED

    When Yggdrasil start to deliver the data to Valhal.

* PRESERVATION_IMPORT_DELIVERY_FAILURE

    If the delivery of data to Valhal somehow fails.

* PRESERVATION_IMPORT_FINISHED

    When the delivery of the data is finished.

* PRESERVATION_IMPORT_FAILURE

    Generic failure for errors, which are not covered by the other failures.


### Example ImportResponse

    {
      type: FILE
      uuid: uuid-1234
      response: 
        state: PRESERVATION_IMPORT_DELIVERY_INITIATED
        detail: “Data retrieved from the BitRepository and is ready for being delivered to the url.”
        date: “Wed Aug 12 13:43:42 CEST 2015”
    }

