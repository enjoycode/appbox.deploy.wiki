### 安装依赖包
``` bash
$> sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
echo "deb https://download.mono-project.com/repo/ubuntu stable-bionic main" | sudo tee /etc/apt/sources.list.d/mono-official-stable.list
$> sudo apt update
$> sudo apt install mono-devel
$> sudo apt install libjemalloc ragel libhwloc libnuma libpciaccess libcrypto++ libboost-all libxml2 xfslibs libgnutls28 liblz4 libsctp systemtap-sdt libyaml-cpp libc-ares
```
### 安装运行时
``` bash
$> git clone https://github.com/enjoycode/appbox.deploy.git
```
### 启动集群的第一个节点
``` bash
$> sudo ./appbox --init=10.211.55.10:9000 --peer=1.1.1
```
--init 指明初始化集群的第一个节点，请修改为本机地址；
--peer 指明本节点的编号, [数据中心编号].[机架编号].[机器编号]