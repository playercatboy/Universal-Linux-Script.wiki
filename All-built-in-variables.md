This page shows all built-in variables.  

# Statements  
### pkg.update 
Update app source.  
Equals ```apt-get update``` or ```yum update```  
### pkg.install
Install softwares from source.  
Equals ```apt-get -y install``` or ```yum -y install```  
### pkg.upgrade
Upgrade your system.  
Equals ```apt-get -y upgrade``` or ```yum -y upgrade```  
### pkg.remove
Uninstall a software.  
Equals ```apt-get -y remove``` or ```yum -y remove```  
### pkg.purge
Uninstall a software & remove configuration files.  
Equals ```apt-get -y purge``` or ```yum -y purge```  
  
# Variables
### sys.os
Returns Linux distribution's name.  
eg: ```"ubuntu"```  
### sys.version
Returns Linux distribution's version.  
eg: ```"16.04"```  
### sys.arch
Returns device's architecture.  
eg: ```"x86_64"```