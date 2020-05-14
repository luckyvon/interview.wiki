# CocoaPods使用CDN安装报错的解决方案

## 问题描述

pod install 安装失败
CDN: trunk URL couldn't be downloaded: https://raw.githubusercontent.com/CocoaPods/Specs/master/Specs/3/2/5/FlipperKit/0.30.1/FlipperKit.podspec.json Response: Couldn't connect to server

## 尝试解决
不要替换cdn源
mac系统下，sudo vim /private/etc/hosts
在hosts文件中加入******(查找的ip address) raw.githubusercontent.com 的映射
重新回到ios目录下，执行pod install 即可成功
域名到ip地址到映射，可以网上找网站进行转换

[如何加速国内Github访问](https://www.jianshu.com/p/66facbd8926a)