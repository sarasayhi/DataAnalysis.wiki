Linux常用命令

***
查看日志：ps -ef | grep '关键词'
删进程：kill -s 9 pid
***
修改权限：chmod -R 755 /home/dirName
***
usergroup  用户组名称  
/home/dirName 目录路径  
chown -R usergroup /home/dirName  
chgrp -R usergroup /home/dirName  
***
-r 就是向下递归，不管有多少级目录，一并删除  
-f 就是直接强行删除，不作任何提示的意思  

删除文件夹实例：  
rm -rf /var/log/httpd/access  
将会删除/var/log/httpd/access目录以及其下所有文件、文件夹  

删除文件使用实例：  
rm -f /var/log/httpd/access.log  
将会强制删除/var/log/httpd/access.log这个文件  
***

软件安装包 postgresql 11.2  
链接：https://pan.baidu.com/s/1E3mL3mcgsPJcClyhzpR47Q   
提取码：ndso 