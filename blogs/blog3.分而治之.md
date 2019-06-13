![](../blogs/3.imgs/puzzle_blue.png)

&emsp;&emsp;系统数据量达到一定程度后必将采用分库分表的方式来提高系统性能，但传统的分库分表方式也必将带来更高的开发复杂程度。新一代的NewSql及NoSql数据库由于天生的分布式存储基因，既保证了能够横向扩展，又可以避免较高的开发复杂程度。AppBoxFuture框架的存储引擎借鉴了新一代分布式数据库分而治之的思想，在设计实体模型时可以指定分区键，存储引擎会根据分区键创建相应的RaftGroup(多个副本)。需要注意的是AppBoxFuture框架的分区策略与NewSql不同，NewSql一般采用自动分裂与合并的方式来管理分区，而框架采用的是一开始就指定分区键的方式，更类似于Cassandra的分区方式，但又不同于Cassandra的分区不能排序。

&emsp;&emsp;在设计实体模型时先要估算数据量来确定是否需要分区存储，一般的基础信息如客户信息之类的不需要分区，但订单之类的动态数据，可以根据年或月份作为分区键，如果是SaaS类的应用，可以用租户Id + 期间作为分区键。

&emsp;&emsp;作者录了个演示视频[演示视频链接](http://player.youku.com/embed/XNDAwODI2OTc4MA==), 简单说明一下演示内容:

* 新建车辆状态(VehicleState)实体模型，加入VehicleId, Lng, Lat成员, 设置分区键为VehicleId;
* 新建测试服务并发插入8万条记录，计算每秒tps(演示视频20行 i < loopCount 应为 j < loopCount)。

&emsp;&emsp;在作者的虚拟机内（I74C8G）的进行单分区并发插入的测试结果如下图, 虚拟机Cpu已经跑满。实际单独测试存储引擎(C++)可达40000/秒，Clr层代码还有优化的空间。
![](../blogs/3.imgs/InsertPerf.png)
![](../blogs/3.imgs/DataView.png)

&emsp;&emsp;作者下一步的开发重点是：
* 设计与实现索引扫描api;
* 设计与实现聚合扫描api，可以并行聚合各分区;
* 实体间关系EntityRef, EntitySet实现。

&emsp;&emsp;如果您觉得该项目将来能帮到您，请您扫以下二维码打赏一下作者；如果您有问题或Bug报告，请在[Github](https://github.com/enjoycode/appbox.deploy)提交。

![](../blogs/3.imgs/Wepay.png)
