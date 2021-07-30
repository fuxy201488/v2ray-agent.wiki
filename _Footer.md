更新系统
1. apt update -y          #Debian/Ubuntu命令
2. apt update -y          #Debian系统命令

安装工具组件
1. yum install -y wget  #CentOS系统命令
2. apt install -y wget  #Debian系统命令

执行Xray一键安装脚本

wget -P /root -N --no-check-certificate "https://raw.githubusercontent.com/fuxy201488/v2ray-agent/master/install.sh" && chmod 700 /root/install.sh && /root/install.sh

该脚本运行一次以后，以后想调出该脚本使用，只需要在 VPS 命令行输入 vasma 即可。

开启BBR加速

输入vasma

选择15

进入安装界面

安装BBR

如果你的VPS是“BBR加速内核”，请输入“11”（使用BBR+FQ加速）即可。  
![](https://www.jamesdailylife.com/wp-content/uploads/2020/11/bbr-picture-2.jpg)

输入“11”后，请在新的对话框里，输入“reboot”，会去重启VPS；VPS重启后，BBR加速的动作就完成了。

![](https://www.jamesdailylife.com/wp-content/uploads/2020/11/bbr-picture-3.jpg)