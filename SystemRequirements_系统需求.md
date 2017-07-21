SystemRequirements_系统需求：

[型号，内存，硬盘，操作系统]

### 1.单台机器：

OS：Ubuntu 16.04 64位

CPU：1+(训练1个棋谱文件)

硬盘：容器数目N X 2G = 最小16G， 最大值=（AI玩家数M X 2G）愿景：1台消息服务器支持10W连接， 最大值是 16G+50000x2G。

内存：JVM 2G ~ 4G 

I/O：Mongodb 速度足够应付，最大值32G，目前满足。

GPU:训练最大值GTX1080，18W局 3小时。

带宽：1M+

### 2.多台分布式：

容器部署图：

![Screenshot of DockerDeploymentDiagram](https://raw.githubusercontent.com/yangboz/2017-2018-computing-thinking/master/Docker/v1/DockerDeploymentDiagram.png)、

更多请参考：
https://github.com/yangboz/2017-2018-computing-thinking/tree/master/Docker/v1

