### Installation of Pi-Box contains several steps:
* [Kernel version downgrade](#kernel-version-downgrade)
* [Updating packages](#updating-packages)
* [Installing python](#installing-python)
* [Installing pip](#installing-pip)
* [Installing wiringpi](#installing-wiringpi)
* [Installing git](#installing-git)
* [Fetching sources](#fetching-sources)  

### Kernel version downgrade
The _wiringPi-Python_ library, that's downloading through _PIP_, can't access GPIO in kernel versions that above **4.4.x**, so kernel version must be downgraded.  
Kernel version can be checked by using `uname -r` command.  
For doing that we must install _rpi-update_ tool: `sudo apt-get install rpi-update -y`.  
After that we can downgrade our kernel version to **4.4.x** (the latest version is **4.4.50+**) by using command `sudo rpi-update 52241088c1da59a359110d39c1875cda56496764`.  
When tool will finish its work, the system must be restarted: `sudo reboot -h`.  
All versions can be found at the [rpi-firmware](https://github.com/Hexxeh/rpi-firmware/commits/master) repository.  

### Updating packages
For fetching info about last packages versions use command `sudo apt-get update`.  
After that you'll need to run `sudo apt-get upgrade -y` command for updating already installed packages.  

### Installing python
For scripts executing we need _Python_ interpreter and _developer's libraries_.  
They can be installed by running command `sudo apt-get install python python-dev -y`.  

### Installing pip
For ability of Python modules installation we need Python packet manager (_PIP_).  
It can be added to our system with help of next command: `sudo apt-get install python-pip -y`.  

### Installing wiringpi
After all we can install _wiringPi_ library using `sudo pip install wiringpi2` command.  

### Installing git
For fetching project sources we need _git_ to be installed.  
It can be done by using command `sudo apt-get install git -y`.  

### Fetching sources
Now project files can be downloaded via _git_ using command `sudo git clone https://github.com/STwilight/Pi-Box /home/pi-box`.  