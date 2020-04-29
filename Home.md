# 切换到jenkins用户

# Mac停止和启动

启动
sudo launchctl load /Library/LaunchDaemons/org.jenkins-ci.plist

停止
sudo launchctl unload /Library/LaunchDaemons/org.jenkins-ci.plist


# 报错处理
1.FAILED TO establish the default connection to the WindowServer

### 如果下载不下来，需要自建梯子
sudo launchctl unload /Library/LaunchDaemons/org.jenkins-ci.plist 

sudo mv /Library/LaunchDaemons/org.jenkins-ci.plist /Library/LaunchAgents/org.jenkins-ci.plist

### 更改下启动和停止
sudo launchctl load /Library/LaunchAgents/org.jenkins-ci.plist

sudo launchctl unload /Library/LaunchAgents/org.jenkins-ci.plist


#权限问题
在 MacOS 上使用 dmg 安装包安装完 Jenkins 之后，发了 Jenkins 自动在系统里新建了一个名为 jenkins 的用户。默认的，Jenkins 程序里的自动化构建操作都是以这个用户身份来进行的，所以有时会出现一些权限问题，解决方法就是修改 Jenkins 配置文件，把 Jenkins 运行的默认账户改成平时用的账户。

停止Jenkins
sudo launchctl unload /Library/LaunchDaemons/org.jenkins-ci.plist

 修改Group和User
 <用户名>填写你的MacOS用户名，不知道的可以在命令行使用whoami查看，不需要尖括号
 sudo vim +1 +/daemon +’s/daemon/staff/’ +/daemon +’s/daemon/<用户名> +wq org.jenkins-ci.plist

 可能相应文件夹的权限
sudo chown -R <用户名>:staff /Users/Shared/Jenkins/
sudo chown -R <用户名>:staff /var/log/jenkins/

 启动Jenkins
sudo launchctl load /Library/LaunchDaemons/org.jenkins-ci.plist



