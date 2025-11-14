# install-temius

- 安装包
链接: https://pan.baidu.com/s/1W7jW4DHhW36BwHvU872GDg 提取码: xwk6

## 方式一
- 下载文件，如下图所示
![alt text](img/image-13.png)
- 进入windows目录，将termius.exe文件复制到想放置的目录下
- 断开网络，运行termius.exe，安装termius
- 右键桌面上出现的termius图标，点击属性
![alt text](img/image-14.png)
- 进入resources目录
![alt text](img/image-15.png)
- 删掉app-update.yml文件
![alt text](img/image-16.png)
- 将app目录整体复制到resources目录
![alt text](img/image-17.png)
- 连接网络，打开Termius，登录账号,关闭，然后再重启
- 出现下图即为成功
![alt text](img/image-18.png)
---

## 方式二
- 下载文件，如下图所示
![alt text](img/image-13.png)
- 进入windows目录，将termius.exe文件复制到想放置的目录下
- 断开网络，运行termius.exe，安装termius
- 右键桌面上出现的termius图标，点击属性
![alt text](img/image-14.png)
- 进入resources目录
![alt text](img/image-15.png)
- 删掉app-update.yml文件
![alt text](img/image-16.png)
- 安装npm环境，先打开cmd，运行npm -v检查是否有npm下载包，如果没有请去安装npm和node。官网地址：http://nodejs.cn/download/，建议下载14任意版本，比较稳定，安装过的这步骤不需要去管
![alt text](img/image.png)
![alt text](img/image-1.png)
- 安装好两个环境后，以管理员身份运行命令提示符cmd，输入命令
```bash
npm install -g asar
```
![alt text](img/image-2.png)
![alt text](img/image-3.png)
- 以管理员身份打开的命令提示符，进入Termius的resource目录
![alt text](img/image-4.png)
- 运行命令，会出现新的app文件夹
```bash
asar e app.asar app
```
![alt text](img/image-5.png)
- vscode打开目录 app\js\ui-process.js
![alt text](img/image-6.png)
- ctrl+a全选，然后右键，格式化代码一下
![alt text](img/image-7.png)
- 搜索 function Gl(e)找到图示位置，修改成对应图片的样子
![alt text](img/image-8.png)
- 搜索function Ol(e)找到，修改成图片红色框的样子
![alt text](img/image-9.png)
- 打开/Resources/app/js/background-process.js，进行修改
![alt text](img/image-10.png)
- 搜索 await this.api.bulkAccount，将 const e=await this.api.bulkAccount(); 修改为 var e=await this.api.bulkAccount();然后在这个var e=await this.api.bulkAccount();语句后面加入
```js
e.account.pro_mode=true;e.account.need_to_update_subscription=false;e.account.current_period={"from": "2022-01-01T00:00:00","until": "2099-01-01T00:00:00"};e.account.plan_type="Premium";e.account.user_type="Premium";e.student=null;e.trial=null;e.account.authorized_features.show_trial_section=false;e.account.authorized_features.show_subscription_section=true;e.account.authorized_features.show_github_account_section=false;e.account.expired_screen_type=null;e.personal_subscription={"now": new Date().toISOString().slice(0, -5),"status": "SUCCESS","platform": "stripe","current_period": {"from": "2022-01-01T00:00:00","until": "2099-01-01T00:00:00"},"revokable": true,"refunded": false,"cancelable": true,"reactivatable": false,"currency": "usd","created_at": "2022-01-01T00:00:00","updated_at": new Date().toISOString().slice(0, -5),"valid_until": "2099-01-01T00:00:00","auto_renew": true,"price": 12.0,"verbose_plan_name": "Termius Pro Monthly","plan_type": "SINGLE","is_expired": false};e.access_objects=[{"period": {"start": "2022-01-01T00:00:00","end": "2099-01-01T00:00:00"},"title": "Pro"}];
```
- 如图
![alt text](img/image-11.png)
- 启动Termius，登录账号，重启Termius，出现下图所示，即破解成功
![alt text](img/image-12.png)