&emsp;&emsp;框架内的服务模型（ServiceModel）用于处理各类业务逻辑（如最简单的CRUD操作），在设计时以类似于伪代码的形式存在，发布时后端会通过Roslyn转换并编译为运行时代码。为了方便开发者更简单的调试服务模型，作者利用开源的netcoredbg初步实现了在线调试功能。

# 一、实现原理
&emsp;&emsp;原本想参照VSCode实现调试功能，但VSCode使用的vsdbg调试器有许可限制，无法用于第三方IDE，好在GitHub上的netcoredbg项目使用MIT许可且支持VSCode的调试协议。作者画了个流程图简要说明一下调试流程：
![](imgs/19_DebugFlow.png)

1. WebIDE定位需要调试的服务方法并设置相应的断点后启动调试（如果方法有参数则需要输入参数值）；
2. 服务端DebugService收到调试请求后转换并编译Debug版本的服务代码，然后启动netcoredbg子进程（需要重定向标准输入输出，netcoredbg通过标准输入输出接收调试指令并响应），初始化调试子进程后发送运行命令启动AppContainer子进程，AppContainer子进程在启动时加载已编译好的目标服务实例并注入容器内；
3. 服务端DebugService在一切准备就绪后发送调用服务方法（调试目标）的请求至AppContainer子进程，开始调试过程(处理netcoredbg调试事件)。

> VSCode调试协议参考：
> 1. https://github.com/Microsoft/vscode-debugadapter-node/blob/master/debugProtocol.json
> 2. https://github.com/Microsoft/vscode-debugadapter-node/blob/master/protocol/src/debugProtocol.ts

# 二、调试演示
![](imgs/19_DebugDemo.gif)

>1. 目前仅实现了通过鼠标定位变量查看相应值；
>2. 尚未实现查看虚拟实体类及其成员的值。

# 三、本篇小结
&emsp;&emsp;本篇介绍了如何实现IDE的服务模型调试功能，GitHub上的运行时已更新可供测试。作者还在努力争取到年底前达到基本可用的状态，请您多多点赞支持！