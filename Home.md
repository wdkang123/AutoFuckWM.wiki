Welcome to the AutoFuckWM wiki!
# 正在施工···

# Wiki - 使用说明书

# 1.执行的逻辑为：

1 - 登录 拿到 deviceId

2 - 通过账号密码 在本项目index页面登录 获取到上次打卡的信息

这里有的学校 信息会全部填好 有的每次都需要填 比如我们学校就需要每次都填温度和几个小项

手动填好之后 点击页面底部的“更新数据” 会保存到mysql中

3 - 到了设定的时间点后 程序会自动拿账号密码获取token并激活 同时拿出mysql中的数据进行打卡

这意味着 如果学校的打卡项目有变动 你需要到本项目的index页面中 重新更新数据

4 - 到了设定的时间点后 自动推出微信通知 汇报打卡状况

5 - 循环往复



# 2.如何部署？

首先你先点个star（皮一下···）

1 - 首先你先有阿里云或者腾讯云的服务器（centos7）

2 - 接着把代码克隆到你本地 https://github.com/wdkang123/AutoFuckWM

3 - 申请pushplus的token http://pushplus.hxtrip.com/login?redirectUrl=/message2

4 - 给服务器配置mysql、python3 环境（安装需要的支持库 自己看项目的md中用到的库）

5 - 在本地项目中打开 config.ini 填写相关的信息

6 - 在服务器的mysql上搭建数据库（运行sql文件生成需要的数据库）

7 - 至此 可以部署了

8 - 用finalshell（你习惯的）工具连接到服务器

9 - 把本地项目打个压缩包传上去 并解压

10 - cd到项目的目录下 执行

`nohup python3 main.py & ` 这是开启Flask服务 端口是8086 （需要你到阿里云的控制台 开放8086端口）

11 - 修改tik_tok_fuck.py (直接默认也行 里边就是打卡的时间 默认是零点5分)

12 - `nohup python3 tik_tok_fuck.py &` 这就开启了打卡服务了

