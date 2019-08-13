### 安装依赖包
```bash
$> sudo apt install libjemalloc1 libsnappy1v5 libboost-program-options1.65.1 libboost-system1.65.1 libboost-filesystem1.65.1 libboost-thread1.65.1 libcrypto++6 libgnutlsxx28 libyaml-cpp0.5v5 libxml2 libnuma1 libhwloc5 libc-ares2 libatomic1 libtool
```
### 安装运行时
```bash
$> git clone https://github.com/enjoycode/appbox.deploy.git
```
### 启动集群的第一个节点
```bash
$> sudo ./appbox --init=10.211.55.10:9000 --peer=1.1.1
```
--init 指明初始化集群的第一个节点，请修改为本机地址；
--peer 指明本节点的编号, [数据中心编号].[机架编号].[机器编号]

### 清空数据重新初始化
如果未指明存储目录，数据在同目录下的data目录内。
```bash
$> sudo rm -rf data
```