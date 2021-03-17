# Welcome to Environment setup
# Part A
## Installing Linux Ubuntu 14.04 or 16.04

Installing Linux Ubuntu 16.04 with duel boot 
  1. Download: Desktop image-> 64-bit PC (AMD64) desktop image:   [Linux Ubuntu 14.04](http://support.barrett.com/wiki/BuildingAKernel/Ubuntu14.04-Kernel3.14.17-Xenomai2.6.4)
  2. Use Rufus to create a bootable USB: [Rufus](https://rufus.ie/)
  3. Install the image onto your computer 
```
Notes on an error: "The system is running in low-graphics mode"
1.restart and hold shift 
2.select recovery
3.select root 
4. type: 
sudo apt-get update
sudo apt-get remove ubuntu-desktop
sudo apt-get install ubuntu-desktop
sudo shutdown -r now
5. hold shift on restart 
6. select the Ubuntu vertion you want to acsess.
7. If it dosnt work try agian
```

# Part B
## Download/Installing kernel
```
sudo wget http://web.barrett.com/support/WAM_Installer/linux-image-3.14.17-xenomai-2.6.4.barrett_amd64.deb
sudo wget http://web.barrett.com/support/WAM_Installer/linux-headers-3.14.17-xenomai-2.6.4.barrett_amd64.deb

sudo dpkg -i linux-image-3.14.17-xenomai-2.6.4.barrett_amd64.deb
sudo dpkg -i linux-headers-3.14.17-xenomai-2.6.4.barrett_amd64.deb
```

### Step 2: Install Xenomai 

```
cd /usr/src
sudo wget http://web.barrett.com/support/WAM_Installer/xenomai-2.6.4.tar.bz2
sudo tar -xjf xenomai-2.6.4.tar.bz2
sudo rm xenomai-2.6.4.tar.bz2
```
### Step 3: Updating for GRUB

`sudo update-initramfs -c -k "3.14.17-xenomai-2.6.4.1"`

### Step 4: Set up Xenomai
```
sudo addgroup xenomai
sudo usermod -aG xenomai <computername>

#Identify the xenomai group id number
XENGRPNUM=$(egrep -i "^xenomai" /etc/group | cut -d':' -f 3)

#Add kernel option with group id
sudo sed -i "s/quiet\ splash/quiet\ splash\ xeno_nucleus.xenomai_gid=$XENGRPNUM/" /etc/default/grub

#Update rc.local
sudo sed -i '/exit\ 0/ i\/usr/xenomai/sbin/rtcanconfig\ rtcan0\ -b\ 1000000\ -c\ none\ start' /etc/rc.local
sudo sed -i '/exit\ 0/ i\/usr/xenomai/sbin/rtcanconfig\ rtcan1\ -b\ 1000000\ -c\ none\ start' /etc/rc.local

#Update your grub2 to reflect recent changes
sudo update-grub
#Install Grub Customizer to graphically make our new kernel the default
sudo add-apt-repository -y ppa:danielrichter2007/grub-customizer
sudo apt-get update
sudo apt-get install -y grub-customizer
```

### Step 5: Update Grub
Open the Grub 2 GUI and move kernel 3.14.17-xenomai-2.6.4 to the top of the list and save the configuration `sudo grub-customizer`


### Step 6: Build Xenomai userspace libraries 

```
cd /usr/src/xenomai-2.6.4
sudo ./configure --enable-dlopen-skins
sudo make
sudo make install
sudo chgrp xenomai /dev/rtheap
sudo chgrp xenomai /dev/rtp*

### Step 7: Reboot
You may now reboot your machine and select the Xenomai kernel
'sudo shutdown -r now'

### Step 8: Testing
After booting, make sure you are running the Xenomai kernel:
```
```
$ uname -r
# output -> 3.14.17-xenomai-2.6.4.1
```
# Part C
### Step 1: Reboot Installing LibBarret Library 
Start to follow the README.orig steps or [Link](https://github.com/BarrettTechnology/libbarrett)

```
$prerequisites
sudo apt-get update
sudo apt-get install -y g++ cmake libncurses5-dev spell subversion ssh python-dev python-argparse libeigen3-dev libboost1.46 libgsl0-dev libxenomai-dev libboost-all-dev libboost-thread-dev libboost-python-dev python-visual libgtkglextmm-x11-1.2-dev git

wget http://web.barrett.com/support/WAM_Installer/libconfig-barrett_1.4.5-1_amd64.deb
sudo dpkg -i libconfig-barrett_1.4.5-1_amd64.deb
```

### Step 2: #Get the latest compatible version of libbarrett
```
git clone https://git.barrett.com/software/libbarrett.git
cd libbarrett
cmake .
make
sudo make install

```
continue to follow the steps [here](https://github.com/BarrettTechnology/libbarrett) to configure (we will do later)

* After installing you can go into LibBarret/example to view code: I suggest typing “code .” into the terminal to view code in VS code. 

# Sources:

* [Instalation instructions]( http://support.barrett.com/wiki/BuildingAPC/14-04-1_64_Install)
* [LibBarret Library](https://github.com/BarrettTechnology/libbarrett)

