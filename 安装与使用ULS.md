# 安装
## 一键自动安装脚本  
在终端中执行:  
```
wget --no-check-certificate https://raw.githubusercontent.com/CYRO4S/Universal-Linux-Script/master/uls_install.sh && bash uls_install.sh
```

## 手动安装  
ULS 生来简单。 若您想手动安装ULS，请查看代码中的 "uls_install.sh"  
  
# 运行ULS脚本
使用这条命令:
```
uls [ULS脚本路径]
```  
例如, ```uls test.uls```  
  
若ULS脚本以 ```#!/usr/bin/usl``` 开头，且有可执行权限:  
使用 ```./[USL脚本文件名]``` 来运行。  
例如： ```./test.uls```  
  
# 重新运行系统信息获取
若您的硬件、软件、网路进行过更改，建议您重新运行系统信息获取。使用  
  
```uls --getinfo```  
来重新获取。ULS也将同时更新 device.json 中的内容。