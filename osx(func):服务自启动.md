# 使用 launchctl

launchctl 需要加载一个 plist 文件来实现自启动服务。文件格式可参加 [launchd.plist](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man5/launchd.plist.5.html)

* `~/Library/LaunchAgents` 目录下的 plist，将会对`当前`登录用户加载服务
* `/Library/LaunchAgents` 目录下的 plist，将会对`所有`登录用户加载服务
* `/Library/LaunchDaemons` 目录下的 plist，将会使用 root 权限对`所有`用户加载服务
