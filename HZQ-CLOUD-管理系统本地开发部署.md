# HZQ-CLOUD 管理系统本地开发启动流程

## 1. 准备工作

### 1.1 安装mysql数据库
> 作者使用的是mysql 5.7版本
### 1.2 安装nacos
> 本地开发使用的是单节点安装的nacos。[《nacos-server-1.1.3.zip》](https://github.com/alibaba/nacos/releases)

### 1.3 安装nodejs
> 作者使用的node是`v10.16.3`版本

## 2. 下载代码

### 2.1 下载后端`HZQ-Cloud`代码
```sh
	git clone https://github.com/mmd0308/HZQ-Cloud.git
```

### 2.2 下载前端`HZQ-Cloud-UI`代码
```sh
	git clone https://github.com/mmd0308/HZQ-Cloud-UI.git
```

## 3. 创建数据库，导入表结构
### 3.1 导入auth认证授权中心表结构及数据
- 导入`HZQ-Cloud\hzq-cloud-auth\db`中`hzq_auth.sql`文件
- 所有的服务`client-secret`是`www.hzqing.com`


### 3.2 导入基础业务数据库
- 导入 `HZQ-Cloud\hzq-base-service\db`中`hzq_base.sql`文件

### 3.3 导入操作日志，登录日志数据库
- 导入`HZQ-Cloud\hzq-cloud-log\db`中`hzq_log.sql`文件


## 4. 导入项目及安装依赖
### 4.1 `HZQ-Cloud`
- 使用`idea`直接`open`打开整个`HZQ-CLOUD`项目


![1.png](http://www.hzqing.com:80/fs/doc/63/images/201908/86a02b78-956d-4181-8630-7ce5e48b93bf.png)

### 4.2 `HZQ-Cloud-UI`
- 作者使用的是`vscode`

![2.png](http://www.hzqing.com:80/fs/doc/63/images/201908/2fd0f0b4-e5cb-4192-84ac-87d48aec5ed6.png)

- 进入`hzq-core` 执行 `npm install --registry=https://registry.npm.taobao.org`
- 进入`hzq-dashboard` 执行 `npm install --registry=https://registry.npm.taobao.org`
- 进入`hzq-system` 执行 `npm install --registry=https://registry.npm.taobao.org`


## 5.项目启动

### 5.1 `HZQ-CLOUD`
**1. 检查准备工作是否完成，数据库sql是否导入，nacos服务是否启动。**


**2. 启动基础服务提供者`hzq-base-service/base-provider`**
- 进入`application-dev.yml`修改数据库连接地址，用户名和密码
- 启动服务提供者，运行`BaseProviderApplication`中`main`方法

**3. 启动基础服务消费者，restful服务接口`hzq-base-service/base-rest`**
- 运行`BaseRestApplication`中`main`方法

**4. 启动授权中心`hzq-cloud-auth/auth-service`**
- 进入`application.yml`修改数据库连接地址，用户名和密码
- 运行`AuthServiceApplication`中`main`方法

**5. 启动网关`hzq-cloud-gateway`**
- 运行`HzqCloudGatewayApplication`中`main`方法

**6. 后台服务启动完毕**

### 5.2 `HZQ-CLOUD-UI`

- 进入`hzq-core` 执行 `npm run serve`
- 进入`hzq-dashboard` 执行 `npm run serve`
- 进入`hzq-system` 执行 `npm run serve`


## 6. 本地开发项目启动完毕，页面输入`http://localhost:18080`访问项目
