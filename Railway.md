
# 在 Railway 部署探针 Server

**!!! Raiway 每月已限额 500 hours !!!**

一键模板，快速部署Server, 点 -> 
[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/new/template/kzT46l?referralCode=pJYbdU)

或者 先在右上角 点 star，再 fork 到自己的账号下面

<img width="600" alt="image" src="https://user-images.githubusercontent.com/152173/162917479-58b15ed6-13e9-4745-971b-4b7562d51821.png">


##  注册
先用你的github 登陆 https://railway.app/

## 创建项目

![image](https://user-images.githubusercontent.com/152173/161699876-5894f699-444c-43f6-b6d0-ecfaa0636fc9.png)

![image](https://user-images.githubusercontent.com/152173/161699464-6f6fb365-95b1-4261-aa82-fdb62f8075c1.png)

## 选择你的代码库和分支
![image](https://user-images.githubusercontent.com/152173/161699575-12738b07-7619-4332-8493-fe1ac7bebcb8.png)

## 变量设置
参照图增加以下三个变量
```
PORT=8080
RAILWAY_DOCKERFILE_PATH=Dockerfile.cloud
SRV_CONF=<粘贴你修改好的配置文件config.toml内容，第一次设置可以随便写，反正会报错，见下面>
```

![image](https://user-images.githubusercontent.com/152173/161699605-b731b4d2-b4ea-4ca9-afed-425685304857.png)

## 部署

首次部署会提示crash，是页面设置 SRV_CONF 提交没法换行导致的，等第一次部署crash后，在 Variables 重新编辑粘贴 SRV_CONF 变量即可，重新设置后，在 Deployments 会自动重新部署(有时候会构建失败，随便加一个变量让它重新构建即可，平台问题)

注意是把完整的配置粘贴上去

https://raw.githubusercontent.com/zdz/ServerStatus-Rust/master/config.toml

![image](https://user-images.githubusercontent.com/152173/161700475-491d7c80-13d7-46e5-be10-8d4163c7a386.png)
![image](https://user-images.githubusercontent.com/152173/161700693-f0307f91-8914-4bcd-8f4f-783a5e06de76.png)

## 如上图显示绿色表示 部署 server 成功，打开它自动生成的域名
![image](https://user-images.githubusercontent.com/152173/161700799-e5fcd9ec-54d7-4c3a-9665-ce384c3cfe72.png)


## 运行客户端测试
```
# 在你的机器上下载并运行客户端测试
./stat_client -a https://serverstatus-rust-production.up.railway.app/report -u h1 -p p1
# 后面可以改为你自己的域名
./stat_client -a https://<你的域名>/report -u h1 -p p1
```
![image](https://user-images.githubusercontent.com/152173/161701282-658d5fd6-ac41-4a7e-908a-de1fce305a0d.png)

## 自定义域名
在 Settings 找到 Service Domains修改自动生成的域名或者绑定你自己的域名，按提示设置好CNAME，在Cloudflare设置可以把橙云点亮

![image](https://user-images.githubusercontent.com/152173/161701365-83405006-1dce-4aec-b2b2-1ea59f8cf20d.png)
![image](https://user-images.githubusercontent.com/152173/161701563-f34ec402-1b2e-4d9f-a275-731a0017b0a3.png)

## 添加修改机器

在 Variables, 修改 SRV_CONF 变量，把修改好的配置文件 config.toml 内容粘贴上去，然后她就会自动重新部署 

配置文件可以先在本地用命令测试一下
```
# 测试配置文件是否有效
./stat_server -c config.toml -t
# 根据配置发送测试消息，验证通知是否生效
./stat_server -c config.toml --notify-test
```

![image](https://user-images.githubusercontent.com/152173/161701577-329eef48-2802-4342-b2d8-12dff279a839.png)



