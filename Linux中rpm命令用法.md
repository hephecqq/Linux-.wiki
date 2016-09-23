
|浏览：8558|更新：2014-09-24 14:23|标签：linux 
Linux中rpm命令用法1Linux中rpm命令用法2Linux中rpm命令用法3Linux中rpm命令用法4Linux中rpm命令用法5Linux中rpm命令用法6Linux中rpm命令用法7
分步阅读
一键约师傅
百度师傅为你的电脑系统，选一个靠谱师傅！
rpm 是红帽（RedHat）软件包管理工具，实现类似于 Windows 中的添加/删除程序功能。下面，就来向大家介绍 rpm 命令的用法。

Linux中rpm命令用法
工具/原料
CentOS
一、rpm常用参数
1
rpm －ivh 软件包名
安装软件包并显示安装进度。这个是用得最多的了。
Linux中rpm命令用法
2
rpm -qa
查询已经安装哪些软件包。
Linux中rpm命令用法
3
rpm -q 软件包名
查询指定软件包是否已经安装。
Linux中rpm命令用法
4
rpm -Uvh  软件包名
升级一个软件包。
Linux中rpm命令用法
5
rpm -e 软件包名
删除指定软件包。
Linux中rpm命令用法
END
二、rpm源代码包的安装
以 .src.rpm结尾的文件由软件源代码文件组成，要安装此种 rpm包，需要用下面的命令。
例如
rpm　--recompile　vim-4.6-4.src.rpm   
这个命令将编译源代码，然后安装它。
Linux中rpm命令用法
而以下命令
rpm　--rebuild　vim-4.6-4.src.rpm
在安装之后，会把编译后的可执行文件再包装成RPM软件包，这样，下次安装时就可以直接安装RPM包而不用编译了。
Linux中rpm命令用法
END
注意事项
注意使用rpm命令时，参数要区分大小写。