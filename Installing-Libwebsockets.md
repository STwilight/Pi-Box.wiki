This project needs _[Libwebsockets](https://github.com/warmcat/libwebsockets)_ library to be installed for secure connections establishing via WebSocket.  

### Installation of Libwebsockets library contains several steps:
* [Building and installing OpenSSL library](#building-and-installing-openssl-library)
* [Making symlinks for OpenSSL](#making-symlinks-for-openssl)
* [Installing CMake](#installing-cmake)
* [Building and installing Libwebsockets library](#building-and-installing-libwebsockets-library) 
* [Generating self-signed certificate for testing](#generating-self-signed-certificate-for-testing)

### Building and installing OpenSSL library
We will build and install _[OpenSSL](https://www.openssl.org/)_ from sources.  
For this we need to fetch latest source code from the official [site](https://www.openssl.org/source/).  
In this example I used source code of _[1.1.0f](https://www.openssl.org/source/openssl-1.1.0f.tar.gz)_ version.  

Let's get archive with sources:  
`sudo wget https://www.openssl.org/source/openssl-1.1.0f.tar.gz`  

After that we need to untar fetched archive:  `sudo tar -xvzf openssl-1.1.0f.tar.gz`.  
And go to the containing folder:  `cd openssl-1.1.0f`.  

Now we need to configure _OpenSSL_ building options:  
`sudo ./config --prefix=/usr/local/openssl --openssldir=/usr/local/openssl`.  

When configuration process will be finished, we can run building via `sudo make` command.  
If there are no errors, library can be installed using `sudo make install` command.  
Now library is installed successfully.  

### Making symlinks for OpenSSL
Library's installation script does not making any symlinks, so we need to create them manually:  
`sudo ln -s /usr/local/openssl/lib/libssl.so.1.1 /lib/libssl.so.1.1`  
`sudo ln -s /usr/local/openssl/lib/libcrypto.so.1.1 /lib/libcrypto.so.1.1`  

After that we can check library version by running command:  
`/usr/local/openssl/bin/openssl version`  

### Installing CMake
We need a _[CMake](https://cmake.org/download/)_ of version 2.8 or greater for Libwebsockets library compilation.  
It can be simply installed via `sudo apt-get install cmake -y` command.

### Building and installing Libwebsockets library
_Libwebsockets_ sources are available from official [repository](https://github.com/warmcat/libwebsockets) and we can fetch them:  
`sudo git clone https://github.com/warmcat/libwebsockets.git /home/libwebsockets`  

After that we have to enter source codes directory and create there '_build_' directory:  
`cd /home/libwebsockets`  
`sudo mkdir build`  

Than we must enter the folder, that we have created, and start process of generating build files:  
`cd build`  
`sudo cmake .. -DOPENSSL_ROOT_DIR=/usr/local/openssl -DOPENSSL_LIBRARIES=/usr/local/openssl`  

Ensure, that you have specified the same path, that was used for _OpenSSL_'s building options configuration.  
When _CMake_ will finish their work, the library's sources can be built and installed via following commands:  
`sudo make`  
`sudo make install`  

### Generating self-signed certificate for testing
**Note:** This step is optional and only needed, if you want to run test example of secure WebSocket server.  

For running example of WebSocket secure server, you need to generate the self-signed certificate, that must be located in '_/usr/local/share/libwebsockets-test-server_' folder. It can be done using next commands:  
`cd /usr/local/share/libwebsockets-test-server`  
`sudo openssl req -x509 -newkey rsa:4096 -keyout libwebsockets-test-server.key.pem -out libwebsockets-test-server.pem -days 365`  

Then you must follow to the instructions of the _OpenSSL_'s master.  
When certificate and key was generated, WSS example can be launched by simple command:  
`sudo libwebsockets-test-server --ssl`  

For more details, please refer to the Libwebsocket's test applications description [article](https://github.com/warmcat/libwebsockets/blob/master/README.test-apps.md).