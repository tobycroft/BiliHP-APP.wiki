# C2CGo星火网络
+ C2CGo是多用户版本
+ 每个用户设置独立控制，设置与服务器实时同步
+ 服务器可通过APP或官网配置，设置与服务器实时同步
+ 支持Linux/Win/路由器系统（其他版本的没有需求，就先不编译了）
+ 最新Go编译，性能好，占内存少
+ 每个人听一部分直播间，闪电网络全服共享
+ 支持路由器系统

# C2C超级节点需求
+ 超级节点机器需要外网IP（开启超级节点后启动会检测，如果检测无法通过节点将降级成普通节点运行）
+ Windows版本需要修改注册表，增加MaxUserPort配置，允许软件使用5000-65535端口
+ Linux设备需要内存大于1G（夜间直播间数量达到2w的时候，内存太小会导致程序直接耗尽内存退出）
+ Windows设备内存需要达到3G（恩Windows内存占用就是会更多的，内存不足也会炸）
+ 超级节点需要申请，无法直接使用
+ 超级节点需要开放并允许UDP连入20202端口，如果关闭本端口，超级节点将会使用“单节点”模式运行而不会进化到“多播”模式

# C2C超级节点技术
+ BroadCast-UDP技术，就近连接（打洞技术在研究后上线）
+ 超级节点将纳入BiliHP矿机统计，越快向主网反馈有效弹幕，超级节点将会获得最高的积分，积分采用二分法获得分数，例如一个弹幕积分为10，那么第一个是5，第二个是2.5，第三个是1.25，以此类推
+ 超级节点对外提供WS-BroadCast与HTTP-API礼物数据

# C2C安装部署方法（快速部署）

因为采用静态编译，所以各位无需安装任何环境，下载对应版本即可执行！非常简单！

大家再部署好服务器后，再启动的时候会显示密码，你可以通过APP绑定这个密码，即可绑定你的服务器！

接下来的操作均可通过APP或者PC面板远程操作



### 路由器版本：

    opkg update
    opkg install curl ca-bundle wget screen -y
    curl -O http://pandorabox.tuuz.cc:8000/app/c2c_router_linux
    chmod 777 c2c_router_linux
    ./c2c_router_linux



### Linux服务器版本(已经装过wget可以跳过)：

    yum install wget screen curl -y
    apt install wget screen curl -y
    curl -O http://pandorabox.tuuz.cc:8000/app/c2c_linux
    chmod 777 c2c_linux
    ./c2c_linux



### Windows服务器版本：

    64位：http://pandorabox.tuuz.cc:8000/app/c2c_win64.exe
    
    32位：http://pandorabox.tuuz.cc:8000/app/c2c_win32.exe