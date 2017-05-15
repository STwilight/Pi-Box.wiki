### Installation of Pi-Box contains several steps:
* Updating packages
* Installing apache
* Installing samba
* Installing python
* Installing pip
* Installing wiringpi
* Installing git
* Fetching sources  

### Updating packages
For fetching info about last packages versions use command `sudo apt-get update`.  
After that you'll need to run `sudo apt-get upgrade -y` command for updating already installed packages.  

### Installing apache

### Installing samba

### Installing python
For scripts executing we need _Python_ interpreter and developer's _libraries_.  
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
