在编写Shell脚本时，因发行版不同，要获取系统名称、版本、虚拟化技术、安装软件包等成为了一件非常麻烦的事情。现在，有了通用Linux脚本，一切都变得简单了。  
  
## 何为通用Linux脚本？  
  
通用Linux脚本（Universal Linux Script，ULS，发音：”U-Less”）是一种Linux脚本，有如下的特点：  
* 语言上：与Shell脚本语法完全相同
* 功能上：内置了常用的系统信息变量库和常用命令变量库，只需几个字母就能轻松存取
* 使用上：提供ULS一键安装脚本来安装Python写的ULS翻译程序，执行脚本只需一个命令
  
OK，我们来看两个例子：  
第一，Deb系的OS从源安装软件要用 ```apt-get -y install```，RH系的OS用```yum -y install```。在ULS中，全部以 ```pkg.install``` 代替。ULS脚本在执行时会自动替换为对应不同OS的命令。  
  
第二，是否需要在脚本中判断VPS的虚拟化技术、获取CPU信息、发行版名称及版本？在ULS中，可以使用 dev.virt 、dev.cpu、sys.name、sys.version 代替。在脚本执行时，上述变量会自动被替换为带有两个双引号的字符串，比如：  
```  
echo dev.virt  
```  
在执行时会根据系统信息被替换为：  
```  
echo "kvm"  
```  
## 安装与使用
[前往文章](https://github.com/CYRO4S/Universal-Linux-Script/wiki/ULS%E7%9A%84%E5%AE%89%E8%A3%85%E4%B8%8E%E4%BD%BF%E7%94%A8)