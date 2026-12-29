# 多商户民宿预订管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/50776) · [GitHub](https://github.com/ouyangxiaobai/homestay-booking-vue) · [Gitee](https://gitee.com/asdfasdasdfe/homestay-booking-vue)

本仓库整理自 springbootj470j 主工程。商户维护民宿和房间，用户可以预订、退订并反馈意见。房型和房间资料分别存放在 fangjianleixing 和 fangjianxinxi。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 民宿门户

![民宿门户](docs/1.png)

### 账号注册

![账号注册](docs/2.png)

### 前台表单

![前台表单](docs/3.png)

### 管理端记录列表

![管理端记录列表](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 15 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE springbootj470j CHARACTER SET utf8mb4;
USE springbootj470j;
SOURCE schema.sql;
~~~

## 部署应用

使用 JDK 8 和 Maven，在 [application.yml](src/main/resources/application.yml) 设置数据源 username 与 password，运行 `mvn spring-boot:run`。服务上下文为 `http://localhost:8080/springbootj470j/`。站点源码入口为 [front/index.html](src/main/resources/front/front/index.html)。

### Vue 管理端

进入 [src/main/resources/admin/admin](src/main/resources/admin/admin/package.json) 所在目录，检查 src/utils/base.js 和 vue.config.js 的服务地址。建议在隔离的 Node.js 14 开发环境执行以下命令，浏览器打开终端打印的本地地址。

~~~sh
npm install
npm run serve
~~~

管理端发布前可执行 `npm run build`。地图密钥留空，使用地图时需配置自有密钥。公开版已关闭固定口令重置接口，空库需自行配置测试账号和角色。

请勿将本机数据库口令提交到仓库。

## 功能检查

用测试商户添加民宿、房型和一间客房，切换到测试用户提交预订并退订。核对 fangjianyuding 和 fangjiantuiding，确认两条记录指向同一房间。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
