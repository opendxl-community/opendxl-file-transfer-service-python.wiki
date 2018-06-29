# File Transfer DXL Python Service

See the navigation bar on the right for an overview of File Transfer DXL
Python service, installation and configuration information, and examples.

## Overview

In conjunction with the
[File Transfer DXL Python client library](https://github.com/opendxl-community/opendxl-file-transfer-client-python),
the File Transfer DXL Python service provides the ability to transfer files
via the [Data Exchange Layer](http://www.mcafee.com/us/solutions/data-exchange-layer.aspx)
(DXL) fabric.

OpenDXL brokers are configured by default to limit the maximum size of a message
to 1 MB. The File Transfer DXL Python utilities allow the contents of a file to
be transferred in segments small enough to fit into a DXL message.

This package provides an application which registers a service with the DXL
fabric and a request callback which can store files sent to it. The
[File Transfer DXL Python client library](https://github.com/opendxl-community/opendxl-file-transfer-client-python)
library provides higher-level wrappers for client-side transmission of files.

## Installation

To start using File Transfer DXL Python Service:

* Download the
  [Latest Release](https://github.com/opendxl-community/opendxl-file-transfer-service-python/releases/latest)
* Extract the release .zip file
* View the `README.html` file located at the root of the extracted files.
  * The `README` links to the documentation which includes installation
    instructions and usage examples.
