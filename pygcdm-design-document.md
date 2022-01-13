This is a design document for pygcdm which covers its implementation from a developers perspective. The package is a python implementation of the [gCDM](https://github.com/Unidata/netcdf-java/tree/develop/gcdm) functionality in netcdf-java. gCDM itself is based on [gRPC](https://grpc.io/). In a nutshell, gRPC has language agnostic proto messages that are defined based on the type of data being transferred (netCDF in the case of gCDM/pygcdm). These proto messages are compiled into language specific code by the `protoc` compiler which creates a gRPC communication abstraction in the language of choice for a user (python in the case of pygcdm). 

## Core Functionality
The primary package lives in the `/pygcdm/` folder. The proto files that are compiled by the protoc compiler for use in pygcdm can be found in `/protos/pygcdm/protogen/`; the original proto file can be found at https://github.com/Unidata/netcdf-java/tree/develop/gcdm. Note that if the gCDM proto files change and are recompiled, this may break compatibility with pygcdm. 

The README provides information on how to use protoc to compile from the proto messages. The output can be found at: `/pygcdm/protogen/`; these are the low-level gRPC abstractions that are imported into pygcdm for encoding/decoding files. In general, developers don't need to worry too much about what is in these machine generated files; they are machine generated and expose classes with methods that are used by the developer. 

The main implication of this machine generated code is that it defines a message type that data needs to be "packed into". The main idea for how gRPC works is:
1. Data is "packed" into a gRPC message type (defined in the proto file which is used to create a language specific message construct)
2. Data (in the form of a gRPC message) is transferred via gRPC (this process is abstracted away from the user)
3. Data is "unpacked" from the gRPC message into the original data format.

The transmission exchange is transactional: A client sends a request message and the server responds with the corresponding response message. Two request/response exchanges are currently supported:
1. __Header Request/Response:__ The client sends `HeaderRequest` message - a string containing the file path on the server corresponding to the file of interest. The server responds with a `HeaderResponse` message - netCDF file header information for all variables in the netCDF file by sending titles, dimensions, variables, and attributes. The `HeaderResponse` omits the actual variable data. 
2. __Data Request/Response:__ The client sends a `DataRequest` message - a string containing the file path on the server and a string containing the `variable_spec` (described in the README) which specifies the variable of interest and coordinate indices/slices. The server responds with a `DataResponse` message which contains the variable name and actual coordinate data for the specified variable. 

Besides the protoc generated code, the pygcdm package is comprised of three main functions:
- `netcdf_grpc.py`: This contains some mutual functionality and datatypes used by the encoding/decoding functions. Both the classes contained in `netcdf_encode` and `netcdf_decode` inherit from the class defined in this file. 
- `netcdf_encode.py`: This is the function that takes a netCDF file and packs it into a gRPC message.
- `netcdf_decode.py`: This is the function that takes the gRPC message and unpacks it into a netCDF file.

Currently pygcdm only supports transferring netCDF data and does not have functionality for gridded data which is present in gCDM. The functions are based around the gCDM proto messages which are defined by the [Common Data Model](https://www.unidata.ucar.edu/software/netcdf-java/v4.6/CDM/index.html) specification. 

### `netcdf_grpc.py`
This code creates the `gRPC_netCDF()` class which the classes in the encoding/decoding files can inherit from; it defines some common functionality:
- how to interpret the section (this is defined in the README)
- error handling
- type interpretation (finding numpy equivalents to the types defined in the proto files)

### `netcdf_encode.py`
This code creates the `gRPC_Encode()` class which inherits from the `gRPC_netCDF()` class and encodes netCDF data into a gRPC message for transmission via gRPC. This class has two public functions:
1. `generate_header_from_request`: Interpret `HeaderRequest` and respond with `HeaderResponse` message.
2. `generate_data_from_request`: Interpret `DataRequest` and respond with `DataResponse` message.

This class also has several internal functions that are used for interpreting and creating the response messages.

### `netcdf_decode.py`
This code creates the `gRPC_Decode()` class which inherits from the `gRPC_netCDF()` class and decodes netCDF data from the received gRPC message. This class has one public function: `generate_file_from_response`: this function takes a `HeaderResponse` message and an optional `DataResponse` message to reconstruct the netCDF file (with or without data, contingent on `data` kwarg). This class also has several internal functions that are used for interpreting and decoding the response messages.

## Testing, etc
Several tests are included to verify that pygcdm is transmitting data correctly. These tests can be found in the `/test/` folder. Tests are generally self explanatory or commented to explain their purpose. Tests are automated using github workflows and instructions for running tests are covered in the README. 

Note that the coverage number is low because no tests are included for the `pygcdm/protogen/` folder; these functions are machine generated by the protoc compiler so they are not explicitly tested for. 