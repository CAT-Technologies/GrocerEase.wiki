# Install the pre-requisites
This guide will provide definitive instructions for downloading and installing the required libraries.

## dependencies
Our code is primarily built and developed for the [`Raspberry Pi OS`](https://www.raspberrypi.com/software/). Some libraries are pre-installed on the OS. However, some libraries are needed to be built (from the source).

#### pigpio
`pigpio` is a C library supported on all versions of the `Raspberry Pi OS`. It is a multipurpose software stack that allows controlling the General Purpose Input Outputs or (GPIO).

#### Build from source
It is highly (recommended) to download and install the latest version.

1. The First step is getting the zip file in the root directory of your system or the directory of your choice.
```bash
wget https://github.com/joan2937/pigpio/archive/master.zip
```
2. Once the file is downloaded, unzip the file and extract it to `pigpio-master` folder.
```bash
unzip master.zip
```
3. Run this command to enter the directory.
```bash
cd pigpio-master
```
4. Run make to compile the library. This command builds the code and creates the target.
```bash
make
``` 
5. To install the targets, run this command.
```bash
sudo make install
```
#### Verify the installation
1. To verify the install, run this command.
```bash
sudo ./x_pigpio
```
#### Installing binaries
1. To install binaries, first, update the system.
```bash
sudo apt-get update
```
2. Now, install the binaries.
```bash
sudo apt-get install pigpio python-pigpio python3-pigpio
```
#### Github
This library is also available in [other](https://abyz.me.uk/rpi/pigpio/index.html#Other_Languages) languages as a third-party tool. 

The source code can be found on [Github](https://github.com/joan2937/pigpio) as well.
1. To clone the GitHub repository
```bash
git clone https://github.com/joan2937/pigpio
```

#### WiringPi
Generally, `WiringPi` is already available with standard Raspbian systems. This library (and the instructions) are tested on a Raspberry Pi.

#### Update or install on a Raspbian-lite system
1. To install, run this command
```bash
sudo apt-get install wiringpi
```
#### Github
1. To begin with the download process, you are required to have `git` installed on your system. If you don't already have it, please follow the instructions below.
```bash
sudo apt update
sudo apt install git
```

2. Enter the command below to verify the installation.
```bash
git --version
```

3. To download the repository from Github, run this command.
```bash
git clone https://github.com/WiringPi/WiringPi.git
```

4. This command creates a folder in the current directory called `WiringPi` To enter into the folder
```bash
cd WiringPi
```

5. It is highly recommended to pull the latest updates. To do so, run this command
```bash
git pull origin
```

6. To build the library, run the following command. This builds the file from the source and installs the targets.
```bash
./build
```
#### Verify the installation
1. To verify the installation, simply run this command
```bash
gpio -v
```