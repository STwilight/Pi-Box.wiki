This project needs _[Libwebsockets](https://github.com/warmcat/libwebsockets)_ library to be installed for secure connections establishing via WebSocket.  

### Installation of Libwebsockets library contains several steps:
* [Building and installing OpenSSL Library](#building-and-installing-openssl-library)
* [Making symlinks for OpenSSL](#making-symlinks-for-openssl)
* [Installing CMake](#installing-cmake)
* [Building and installing Libwebsockets Library](#building-and-installing-libwebsockets-library) 

### Building and installing OpenSSL Library
We will build and install _[OpenSSL](https://www.openssl.org/)_ from sources.  
For this we need to fetch latest source code from the official [site](https://www.openssl.org/source/).  
In this example I used source code of _[1.1.0f](https://www.openssl.org/source/openssl-1.1.0f.tar.gz)_ version.  
Let's get archive with source:  `sudo wget https://www.openssl.org/source/openssl-1.1.0f.tar.gz`.  
After that we need to untar fetched archive:  `sudo tar -xvzf openssl-1.1.0f.tar.gz`.  
And go to the containing folder:  `cd openssl-1.1.0f`.  

Now we need to configure OpenSSL building options:  
`sudo ./config --prefix=/usr/local/openssl --openssldir=/usr/local/openssl`.  

When configuration process will be finished, we can run building via `sudo make` command.  
If there are no errors, library can be installed using `sudo make install` command.  
Now library is installed successfully.  

### Making symlinks for OpenSSL
Library's installation script does not making any symlinks, so we need to create them manually:  
`sudo ln -s /usr/local/openssl/lib/libssl.so.1.1 /lib/libssl.so.1.1`  
`sudo ln -s /usr/local/openssl/lib/libcrypto.so.1.1 /lib/libcrypto.so.1.1`  

After that we can check OpenSSL version by running command: `/usr/local/openssl/bin/openssl version`.  

### Installing CMake

### Building and installing Libwebsockets Library
