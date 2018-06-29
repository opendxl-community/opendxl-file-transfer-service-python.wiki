This page provides details regarding the service methods that are exposed by
the File Transfer DXL Python Service.

The File Transfer DXL Python Service uses JSON payloads for `DXL Response`
messages.

## Store

Send a segment of a file to be stored. Each request message contains a single
file segment.

* **DXL Request Topic**
  * `/opendxl-file-transfer/service/file-transfer/file/store` (Default, can be
    overridden. See documentation for the `storeTopic` setting in the
    [Service Configuration](https://opendxl-community.github.io/opendxl-file-transfer-service-python/pydoc/configuration.html#file-transfer-dxl-python-service-dxlfiletransferservice-config)
    section for more information.)
* **Request _[Payload](https://opendxl.github.io/opendxl-client-python/pydoc/dxlclient.message.html#dxlclient.message.Message.payload)_**  
  File segment data (as raw binary)
* **Request _[Other Fields](https://opendxl.github.io/opendxl-client-python/pydoc/dxlclient.message.html#dxlclient.message.Message.other_fields)_** 
  * `segment_number`: (Required) Number which controls the order in which
    the segment is stored (relative to other segments) in the file. For the
    first segment, the value should be `1`. For the next segment, the value
    should be `2`, and so on.
  * `file_id`: (Optional for the first segment, required for other segments) A
    unique identifier which links each of the segment request messages together
    for transmission of a single file. If not specified for the first segment
    request, the service generates its own unique identifier and returns it in
    the response.
  * `result`: (If specified, the message is treated as the last file segment)
    Supported values are:
    * `store` - Commit the transferred segments into the file.
    * `cancel` - Cancel the file storage operation.
  * `name`: (Required for the last segment, ignored for other segments) File
    name under the storage file directory in which to store the file. If the
    name contains subdirectories, for example, `subdir1/subdir2/test.exe`, an
    attempt is made to create the subdirectories before storing the file.
  * `size`: (Required for the last segment, ignored for other segments) The
    expected size (in bytes) of the file to be stored.
  * `hash_sha256`: (Required for the last segment, ignored for other segments)
    The expected SHA-256 computed from the bytes of the complete file.
* **Response Fields**
  * `file_id`: (Returned for all segment requests) Unique identifier assigned
    to the file storage operation.
  * `segments_received`: (Returned for all segment requests) Number of segments
    received for the file so far.
  * `result`: (Returned for the last segment request for a file) If specified,
    indicates the result for the file storage operation, one of:
    * `store` - File was stored.
    * `cancel` - File transfer was cancelled.

### Result (Last Segment) Processing

When processing the `result` specified in the request message, the corresponding
`size` and `hash_256` values are used by the service to verify that that it
has received the proper contents for the file. If this verification fails, the
service sends an 
[ErrorResponse](https://opendxl.github.io/opendxl-client-python/pydoc/dxlclient.message.html#dxlclient.message.ErrorResponse) for the request.

If either the `size` or `hash_256` verification fails or if the final segment
request sent by the client provides a `result` value of `cancel`, any resources
which had been utilized by the service for storing the file (including any
partially-stored file contents) would be purged. The client may choose to send
the `cancel` result, for example, due to an error for which the client intends
to terminate the file transfer.

Once a request has been sent for the last segment in a file, no follow-up
messages should be sent. Any additional requests sent using the `file_id` for
the completed file transfer are interpreted as the start of a new file transfer
attempt.
