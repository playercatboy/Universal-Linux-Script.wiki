## v5: 4/1/2017  
* You can now use ```sys.osbase``` to determine which os is your Linux distribution based on.  
eg: Debian/Ubuntu/Elementary/Kali/Raspbian returns ```"debian"```  
RedHat/CentOS/Fedora returns ```"redhat"```  
* Check for Internet connection before doing update.  
* ULS will return what the converted shell script returns.  
  
## v4: 4/1/2017  
You can now update ULS to the latest version by using ```uls --update``` command.
```pkg.update``` statement is now redefined.  
  
## v3: 3/31/2017  
Add "**sys.root**" variable support.  
You can now easily using this variable to check if the script is run as root.
  
## v2: 3/31/2017  
Remove "pkg.purge" statement support.  
**apt-get purge** is only supported by Debian or Debian-based OS. Use **apt-get purge** directly in ULS instead of **pkg.purge**.  

## v1: 3/30/2017  
Initial commit. ULS is now available for using.    
