This project needs _Libwebsockets_ library to be installed for secure connections establishing via WebSocket.  

### Installation of Libwebsockets library contains several steps:
* [Building and installing OpenSSL Library](#building-and-installing-openssl-library)
* [Making symlinks for OpenSSL](#making-symlinks-for-openssl)
* [Installing CMake](#installing-cmake)
* [Building and installing Libwebsockets Library](#building-and-installing-libwebsockets-library) 

### Building and installing OpenSSL Library
We will build and install _OpenSSL_ from sources.  
For this we need to fetch latest source code from the official [site](https://www.openssl.org/source/).  
In this example I used source code of _1.1.0f_ version. Let's get archive with source:  
`sudo wget https://www.openssl.org/source/openssl-1.1.0f.tar.gz`  
After that we need to untar fetched archive:  
`sudo tar -xvzf openssl-1.1.0f.tar.gz`  
And go to the containing folder:  
`cd openssl-1.1.0f`

### Making symlinks for OpenSSL

### Installing CMake

### Building and installing Libwebsockets Library
