StatusList_状态列表，User(玩家)，Gamer(游戏)，Aier(智能代理)状态列表，有限状态机优化参考如下：

#### User(玩家)

##### unTENANTED("untenanted", 1), STANDBY("standby", 0), PLAYING("playing", 3),TENANTED("tenanted",2);

| 状态|说明|
:---: | ---
| 0|数据库创建并等待|
| 1|资源未租赁并等待|
| 2|资源已租赁并等待|
| 3|比赛中|

#### Gamer(游戏)

##### STANDBY("standby", 0), PAIRED("paired", 1), PLAYING("playing", 2), ENDED("ended", 3),SAVED("saved", 4);

| 状态|说明|
:---: | ---
| 0|数据库创建并等待|
| 1|玩家已配对并等待|
| 2|比赛中|
| 3|比赛结束|
| 3|比赛结果已保存|

#### Aier(智能代理)

##### STANDBY("standby", 0), PROPROCESS("preprocess", 1),TRAINING("training", 2),TRAINED("trained",3);

| 状态|说明|
:---: | ---
| 0|数据库创建并等待|
| 1|训练预处理|
| 2|训练中|
| 3|训练完成|