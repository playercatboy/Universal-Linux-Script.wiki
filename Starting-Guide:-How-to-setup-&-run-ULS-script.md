# Setup
## Auto-install script  
Simply execute this in terminal:  
```
wget https://raw.githubusercontent.com/CYRO4S/Universal-Linux-Script/master/uls_install.sh && bash uls_install.sh
```

## Manually install  
First, ULS needs **wget** & **virt-what** & **python3** to work, so install these apps.  
Execute this in terminal on Debian / Ubuntu / Elementary:  
```
apt-get -y install wget virt-what python3 dos2unix  
```  
Execute this in terminal on RedHat / Fedora / CentOS:  
```
yum -y install wget virt-what python3 dos2unix  
```  
  

Then, download **uls.py** from Github, make it executable:  
```
wget https://raw.githubusercontent.com/CYRO4S/Universal-Linux-Script/master/uls.py && chmod +x uls.py  
dos2unix uls.py  
```  
  
Then, make ULS a true command:  
```   
mkdir /usr/share/usl  
mv uls.py /usr/share/usl/usl.py  
ln /usr/share/usl/usl.py /usr/bin/usl  
```

Finally, let ULS get your system information and generate device.json:  
```
uls --getinfo  
```
  
# Run ULS script
Simply use this:
```
uls [Path-to-ULS-script]
```  
For example, ```uls test.uls```  
  
If a USL script is beginning with ```#!/usr/bin/usl```,and it's executable:  
Simply use ```./[USL-filename]``` to run.  
For example, ```./test.uls```