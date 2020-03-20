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



