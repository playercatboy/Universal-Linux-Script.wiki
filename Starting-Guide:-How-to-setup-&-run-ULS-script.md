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
apt-get -y install wget virt-what python3  
```  
Execute this in terminal on RedHat / Fedora / CentOS:  
```
yum -y install wget virt-what python3  
```  
  
Then, download **uls.py** from Github, make it executable:  
```
wget https://raw.githubusercontent.com/CYRO4S/Universal-Linux-Script/master/uls.py && chmod +x uls.py  
```  
Finally, let ULS get your system information and generate device.json:  
```
./uls.py --getinfo  
```
  
# Run ULS script
Simply use this:
```
./uls.py [Path-to-ULS-script]
```  
For example, ```./uls.py test.uls```