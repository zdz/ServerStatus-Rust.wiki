# ✨ Rust 版 ServerStatus

## 功能说明

###  1. 详细表
版本要求 >= v1.4.0

首先在 `config.toml` 配置 `admin_user` 和 `admin_pass`，如果没配置，会随机生成一组密码

<img width="1180" alt="image" src="https://user-images.githubusercontent.com/152173/165542022-87c4ba0f-6c00-42fd-8ee7-42b2e033a7c1.png">

然后打开以下地址 `https://<your domain>/detail`，输入后台用户名和密码，或者直接打开网址 `https://admin_user:admin_pass@<your domain>/detail`。
注：如果表格没能对齐，请自行安装页面所需要的等宽字体([霞鹜文楷](https://github.com/lxgw/LxgwWenKai))

<img width="1471" alt="image" src="https://user-images.githubusercontent.com/152173/165542816-4acae6c2-28b6-4f25-b56f-28ac1f7f08d6.png">


### 2.地图

版本要求 >= v1.4.0

打开以下地址 `https://<your domain>/map`，输入后台用户名和密码，或者直接打开网址 `https://admin_user:admin_pass@<your domain>/map` 。

注：同一机房相同坐标会覆盖显示为一个点

<img width="1133" alt="image" src="https://user-images.githubusercontent.com/152173/165547405-b05d7511-3e96-4553-b59e-0e37fd21c433.png">
