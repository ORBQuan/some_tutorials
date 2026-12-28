# 在Docker中使用Ubuntu

### 创建docker镜像

#### 1.创建工作目录

```
mkdir dockerwork
cd dockerwork
```

#### 2.编写`dockerfile`

```
FROM ubuntu:16.04
CMD ["/bin/bash"]
```

#### 3.构建镜像

```
$env:DOCKER_BUILDKIT=0 #windows使用该指令关闭BuildKit 测试
docker build -t ubuntu16 .
```



### 创建和使用容器

#### 1.创建docker容器（无法投射UI到主系统）

```
docker run -it ubuntu16
```

#### 2.创建容器时挂载X11 socket

```
docker run -it \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v $(pwd):/workspace \
  ubuntu16 \
  /bin/bash
```

#### **如果是windows就使用XServer**

```
docker run -it --name ubuntu16-gui -e DISPLAY=host.docker.internal:0.0 -v ${PWD}:/workspace ubuntu16 /bin/bash
```



#### 3.查看所有容器

```
sudo docker ps -a
```

#### 4.删除容器

```
docker rm [CONTAINER ID]
```

#### 5.只创建，不启动

```
sudo docker create -it --name con_ubuntu16 ubuntu16
```

#### 6.启用已有容器

```
sudo docker start -ai con_ubuntu16
```



### 修改ubuntu系统的源

#### 1.添加arm64架构支持

```
# 查看当前架构
dpkg --print-architecture          # 应该是 amd64
dpkg --print-foreign-architectures # 查看已添加的其他架构

# 添加 arm64 架构支持
sudo dpkg --add-architecture arm64

# 验证
dpkg --print-foreign-architectures # 应该显示 arm64
```



#### 2.修改/etc/apt/sources.list文件

##### 用于**Ubuntu16**

```
# amd64
deb [arch=amd64] http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ xenial main restricted universe multiverse
deb [arch=amd64] http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ xenial-updates main restricted universe multiverse
deb [arch=amd64] http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ xenial-security main restricted universe multiverse
deb [arch=amd64] http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ xenial-backports main restricted universe multiverse

# arm64
deb [arch=arm64] http://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ xenial main restricted universe multiverse
deb [arch=arm64] http://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ xenial-updates main restricted universe multiverse
deb [arch=arm64] http://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ xenial-security main restricted universe multiverse
deb [arch=arm64] http://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ xenial-backports main restricted universe multiverse
```

##### 用于**Ubuntu20**

```
deb [arch=amd64] http://archive.ubuntu.com/ubuntu/ focal main restricted
deb [arch=amd64] http://archive.ubuntu.com/ubuntu/ focal-updates main restricted
deb [arch=amd64] http://archive.ubuntu.com/ubuntu/ focal universe
deb [arch=amd64] http://archive.ubuntu.com/ubuntu/ focal-updates universe
deb [arch=amd64] http://archive.ubuntu.com/ubuntu/ focal multiverse
deb [arch=amd64] http://archive.ubuntu.com/ubuntu/ focal-updates multiverse
deb [arch=amd64] http://archive.ubuntu.com/ubuntu/ focal-backports main restricted universe multiverse
deb [arch=amd64] http://security.ubuntu.com/ubuntu/ focal-security main restricted
deb [arch=amd64] http://security.ubuntu.com/ubuntu/ focal-security universe
deb [arch=amd64] http://security.ubuntu.com/ubuntu/ focal-security multiverse

deb [arch=arm64] http://ports.ubuntu.com/ubuntu-ports focal main restricted universe multiverse
deb-src [arch=arm64] http://ports.ubuntu.com/ubuntu-ports focal main restricted universe multiverse
deb [arch=arm64] http://ports.ubuntu.com/ubuntu-ports focal-updates main restricted universe multiverse
deb-src [arch=arm64] http://ports.ubuntu.com/ubuntu-ports focal-updates main restricted universe multiverse
deb [arch=arm64] http://ports.ubuntu.com/ubuntu-ports focal-backports main restricted universe multiverse
deb-src [arch=arm64] http://ports.ubuntu.com/ubuntu-ports focal-backports main restricted universe multiverse
deb [arch=arm64] http://ports.ubuntu.com/ubuntu-ports focal-security main restricted universe multiverse
deb-src [arch=arm64] http://ports.ubuntu.com/ubuntu-ports focal-security main restricted universe multiverse
```



### 安装必要的程序

##### 安装交叉编译器

```
sudo apt install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu
```



##### 安装xcb相关库

```
apt install \
    libxcb-xinerama0 \
    libxcb-xkb1 \
    libxcb-randr0 \
    libxcb-shape0 \
    libxcb-sync1 \
    libxcb-xfixes0 \
    libxcb-glx0 \
    libxcb-util1 \
    libxcb-icccm4 \
    libxcb-image0 \
    libxcb-keysyms1 \
    libxcb-xinerama0 \
    libxkbcommon-x11-0 \
    libxkbcommon0 \
    libgl1-mesa-glx \
    libxrender1 \
    libxext6
```



##### 安装xcb的arm64库

```
sudo apt install \
    libxcb-xinerama0:arm64 \
    libxcb-xkb1:arm64 \
    libxcb-randr0:arm64 \
    libxcb-shape0:arm64 \
    libxcb-sync1:arm64 \
    libxcb-xfixes0:arm64 \
    libxcb-glx0:arm64 \
    libxcb-util1:arm64 \
    libxcb-icccm4:arm64 \
    libxcb-image0:arm64 \
    libxcb-keysyms1:arm64 \
    libxkbcommon-x11-0:arm64 \
    libxkbcommon0:arm64 \
    libgl1-mesa-glx:arm64 \
    libxrender1:arm64 \
    libxext6:arm64
```

