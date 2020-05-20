Google Protocol Buffer를 이해하기 위해서 아래의 API문서 페이지를 참조하였다.

[https://googleapis.dev/python/protobuf/latest/](https://googleapis.dev/python/protobuf/latest/)

<br>

## google.protobuf.descriptor.FileDescriptor

 class google.protobuf.descriptor.FileDescriptor(name, package, options=None, serialized_options=None, serialized_pb=None, dependencies=None, public_dependencies=None, syntax=None, pool=None)¶

**name**: name of file, relative to root of source tree.  
**package**: name of the package  
**syntax**: string indicating syntax of the file (can be “proto2” or “proto3”)  
**serialized_pb**: (str) Byte string of serialized 