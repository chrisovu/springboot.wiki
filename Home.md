应用部署手册
==========

### 部署目录规范：
`current`：用于存放解压后应用文件。

`releases`: 用于存放应用部署历史版本。

`shared`: 用于存放应用外部配置文件，日志，上传目录等文件。

### 部署方法：
***首次部署***

创建`current`、`releases`、`shared`文件夹，然后进入`shared`目录并创建`config`、`logs`、`work`文件夹(`config`目录用于存放应用外部配置文件，`logs`用语存放应用日志文件， `work`存放应用运行相关信息)，然后进入current创建`logs`、`work`软连接。

Linux服务器示例：

```bash
#此目录是应用部署根目录，可根据实际情况调整
cd /opt/emis
#具体应用目录
mkdir emis-dcs-webapp
cd /opt/emis/emis-dcs-webapp
#创建current、releases、shared目录
mkdir current && mkdir releases && mkdir shared
cd shared
#创建config、logs、work目录
mkdir config && mkdir logs && mkdir work
cd current
#创建logs软连接
ln -s /opt/emis/emis-dcs-webapp/shared/logs logs
#创建work软连接
ln -s /opt/emis/emis-dcs-webapp/shared/work work
```


***接下来是常规部署步骤：***

1. 上传应用构建的应用文件`emis-dcs-webapp.tar`

1. 解压应用文件`emis-dcs-webapp.tar`，解压后会有两个文件夹`bin`和`lib`（文件夹`bin`是应用启动脚本，文件夹`lib`是应用运行所需的依赖包和业务代码包），然后将`bin`和`lib`拷贝到`current`目录。

1. 启动应用

 Linux版：

 ```bash
#进入 current 目录
cd /opt/emis/emis-dcs-webapp/current
#执行启动命令，注意命令后面带的参数
#参数说明：
#spring.pid.file  用于记录应用运行的进程id
#spring.config.location 用于制定应用外部配置目录
#spring.profiles.active 用于指定应用启动的环境
nohup ./bin/emis-dcs-webapp --spring.pid.file=/opt/emis/emis-dcs-webapp/shared/tmp/application.pid --spring.config.location=file:/opt/emis/emis-dcs-webapp/shared/config/ --spring.profiles.active=test >/dev/null 2>&1 &
```

 Windows Server版：

 ```bash
 #创建Windows 服务命令
 #说明：
 #EmisDcsWebapp为服务名，可根据具体情况修改
 #注意等号(=)右边的空格，这是必须的
 #binPath里面的参数参考Linux
 #spring.config.location后面的值有特别之处，file后面是三个‘/’，注意这不是误写
 sc create "EmisDcsWebapp" start= auto binPath= "D:/apps/emis/emis-dcs-webapp/bin/emis-dcs-webapp.bat --spring.config.location=file:///D:/apps/emis/emis-dcs-webapp/shared/config/ --spring.profiles.active=test /k cmd" DisplayName= "EmisDcsWebapp"
 #卸载(删除)windows 服务（当你发现创建服务参数有误或需要修改服务参数时可使用）
 sc delete "EmisDcsWebapp"
 ```
 ***按照以上命令创建服务完成，即可到windows的服务管理里面启动服务了***
