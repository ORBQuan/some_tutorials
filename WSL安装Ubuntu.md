### WSL安装Ubuntu

##### 查看可安装的系统

```
wsl --list --online
```



##### 从web下载安装

```
wsl --install -d Ubuntu --web-download
```



##### 默认启动Systemd和DBus

```
sudo vim /etc/wsl.conf
```

粘贴以下文本

```
[boot]
systemd = true
```



##### 启动图形化Software & Updates

```
sudo software-properties-gtk
```



##### 配置中文语言环境

```
sudo apt install -y fonts-wqy-zenhei fonts-wqy-microhei fonts-noto-cjk language-pack-zh-hans
sudo locale-gen zh_CN.UTF-8
sudo update-locale LANG=zh_CN.UTF-8 LC_ALL=zh_CN.UTF-8
echo 'export LANG=zh_CN.UTF-8' >> ~/.bashrc
echo 'export LC_ALL=zh_CN.UTF-8' >> ~/.bashrc
source ~/.bashrc
```



##### 将QtCreator加入环境变量

```
echo 'export PATH=$PATH:/home/user/Qt5.12.0/Tools/QtCreator/bin' >> ~/.bashrc
source ~/.bashrc
```



##### 将WSL的输出连接到windows的XLaunch

环境变量加入

```
export DISPLAY=$(ip route | grep default | awk '{print $3}'):0
```





##### 美化文件管理器

```
# 安装必要的工具
sudo apt install git gnome-tweaks -y

# 克隆 Fluent 图标主题仓库
git clone https://github.com/yeyushengfan258/Win11-icon-theme.git
cd Win11-icon-theme

# 运行安装脚本
./install.sh

# 运行优化工具,外观->图标->Win11
./gnome-tweaks
```

