Yggdrasil receives messages from Valhal via a preservation channel on RabbitMQ.
These messages all have the type 'PreservationRequest' and are mapped upon reception to the java class dk.kb.yggdrasil.json.PreservationRequest.

Other types of messages can be added later, these will then be mapped to other java classes.

There are two types of workflows for this type of message:
* **Metadata and content** Workflow 
* **Metadata** Workflow

Both workflows require that the fields 'update_URI', 'Preservation_profile' and 'UUID' are set. If these fields aren’t set, the message changes to failstate: PRESERVATION_REQUEST_RECEIVED_BUT_INCOMPLETE.

All messages are assigned a PreservationRequest state object after they have been validated.

If the Content_URI is set in the message, a Metadata and content workflow is started otherwise a Metadata workflow is started.

### Metadata and content workflow
Prerequisite for starting the Workflow: The state is PRESERVATION_REQUEST_RECEIVED

1. Download content and store the data in a temporary file (add reference to the temporary file in the state object)
2. Transform metadata to an appropriate preservation format (save the metadata in a temporary file, and save a reference in the state object)
3. Insert the metadata and content into a WARC file
4. Upload the WARC file to the bitrepository and send the warc package id generated on Yggdrasil to Valhal

### Metadata workflow

Prerequisite for starting the Workflow: The state is PRESERVATION_REQUEST_RECEIVED

1. Transform the metadata to an appropriate preservation format (save the metadata in a temporary file, and save a reference in the state object)
2. Insert the metadata into a WARC file
3. Upload the WARC file to the bitrepository and send the warc package id generated on Yggdrasil to Valhal

After each step, update the preservationState on Valhal via the Update_URI'en.
If the step is completed successfully, proceed to the next step, otherwise stop the process.
