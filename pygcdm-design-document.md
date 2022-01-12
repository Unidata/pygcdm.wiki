This is a design document for pygcdm which covers its implementation from a developers perspective. The package is a python implementation of the [gCDM](https://github.com/Unidata/netcdf-java/tree/develop/gcdm) functionality in netcdf-java. gCDM itself is based on [gRPC](https://grpc.io/). In a nutshell, gRPC has language agnostic proto messages that are defined based on the type of data being transferred (netCDF in the case of gCDM/pygcdm). These proto messages are compiled into language specific code by the `protoc` compiler which creates a gRPC communication abstraction in the language of choice for a user (python in the case of pygcdm). 

## Core Functionality
The primary package lives in the `/pygcdm/` folder. The proto files that are compiled by the protoc compiler for use in pygcdm can be found in `/protos/pygcdm/protogen/`; the original proto file can be found at https://github.com/Unidata/netcdf-java/tree/develop/gcdm. Note that if the gCDM proto files change and are recompiled, this may break compatibility with pygcdm. 

The README provides information on how to use protoc to compile from the proto messages. The output can be found at: `/pygcdm/protogen/`; these are the low-level gRPC abstractions that are imported into pygcdm for encoding/decoding files. In general, developers don't need to worry too much about what is in these machine generated files; they are machine generated and expose classes with methods that are used by the developer. 

The main implication of this machine generated code is that it defines a message type that data needs to be "packed into". The main idea for how gRPC works is:
1. Data is "packed" into a gRPC message type (defined in the proto file which is used to create a language specific message construct)
2. Data (in the form of a gRPC message) is transferred via gRPC (this process is abstracted away from the user)
3. Data is "unpacked" from the gRPC message into the original data format.

Besides the protoc generated code, the pygcdm package is comprised of three main functions:
- `netcdf_grpc.py`: This contains some mutual functionality and datatypes used by the encoding/decoding functions. Both the classes contained in `netcdf_encode` and `netcdf_decode` inherit from the class defined in this file. 
- `netcdf_encode.py`: This is the function that takes a netCDF file and packs it into a gRPC message.
- `netcdf_decode.py`: This is the function that takes the gRPC message and unpacks it into a netCDF file.

Currently pygcdm only supports transferring netCDF data and does not have functionality for gridded data which is present in gCDM.

### `netcdf_grpc.py`
At a high level this function creates the `gRPC_netCDF()` class which the classes in the encoding/decoding files can inherit from; it defines some common functionality such as how to interpret the section (this is defined in the README), error handling, and type interpretation (finding numpy equivalents to the types defined in the proto files). 

### `netcdf_encode.py`

### `netcdf_decode.py`

## Testing, etc
